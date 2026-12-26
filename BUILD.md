# Building your own

If you want to tinker with the code or just dislike downloading binaries from strangers on github, here's how the compile script works and how to use it.

### Prerequisites for building
* Any Linux system
* podman
* qemu-user with binfmt support for cross architecture builds
  <br>(for Debian: `apt-get install qemu-user-static`)
* AppImageLauncher NOT installed ([interferes](https://github.com/TheAssassin/AppImageLauncher/issues/407) with running AppImages inside containers)

If you don't meet the prerequisites, the [Dockerfile](https://github.com/Korkman/macemu-cat7-appimage/blob/main/docker/Dockerfile) might still be of help.

### Compile
```
git clone https://github.com/Korkman/macemu-cat7-appimage.git
cd macemu-cat7-appimage
./compile
```
The process will delete all files in the directory "output" and produce a new build.
`compile` takes up to three optional arguments: platform, "debug" and target stage.
Platform choices can be found within `compile` (only x86_64 is released and tested), target stage choices within the Dockerfile.
Examples:
```
# build combined package for x86_64
./compile x86_64
# build BasiliskII package only, for x86_64
./compile x86_64 basilisk2
# leave out the second, patched SheepShaver x86_64 binary (see PATCHES.md below)
SKIP_LOWMEM_BINARY=y ./compile x86_64
# build without running the tests (see Tests below)
SKIP_TESTS=y ./compile x86_64
# enter debug shell for the SheepShaver build environment in i386
./compile i386 debug buildenv-sheepshaver
```
The "debug" mode enters a shell at the desired stage instead of producing an output directory.
The compile directory is available in `/compiledir`.

### Purge images
Once you are satisfied with your build you can purge the created images to reclaim
disk space with

```
podman rmi $(podman images -q macemu-build)
podman system prune
```
(the latter is a generic command to delete all unused
and untagged images)

### The build process explained
Builds are done through use of a Dockerfile. The script `compile` passes configuration variables to `podman build`. This makes the base distribution easily swappable (as long as it's Debian based) and keeps build dependencies in easy to purge containers. Also each step inside the Dockerfile is cached, so iterations are quick when something breaks or changes are made.

### Relation to macemu-appimage-builder
This repository is a copy of [macemu-appimage-builder](https://github.com/Korkman/macemu-appimage-builder) with a different emulator source and different names. To take over its changes:
```
git fetch https://github.com/Korkman/macemu-appimage-builder.git main
git merge FETCH_HEAD
```

### Emulator source
The emulators are built from the branch `appimage` of [Korkman/macemu-cat7](https://github.com/Korkman/macemu-cat7), which follows [cat7/macemu-cat7](https://github.com/cat7/macemu-cat7) and adds a few changes. The branch `appimage-release` has the newest release of cat7 with the same changes. [PATCHES.md](docker/build/PATCHES.md) describes them.

To build something else:
```
# another branch or tag, for example an earlier version of the source
MACEMU_REF=appimage-<date>-<commit> ./compile x86_64
# cat7's source without our changes
MACEMU_REPO=https://github.com/cat7/macemu-cat7 MACEMU_REF=usb-passthrough SKIP_LOWMEM_BINARY=y ./compile x86_64
# your own copy of the source, in docker/build/macemu
MACEMU_SOURCE=local ./compile x86_64
```

### Releases
The workflow [release.yml](.github/workflows/release.yml) runs daily and builds the platforms listed in it (x86_64) if one of these is the case:
1. cat7 has published a new release or edited the newest one. cat7 releases the emulators separately, for example as `sheepshaver-2026-12-22` and `basiliskii-2026-12-22`. The AppImages of both become the release `2026-12-22`, and AppImage tools update them to the next release.
2. Otherwise, if the development version or the files which affect the build have changed. The AppImages replace those of the prerelease `continuous`.

If both are the case, the development version follows in the next run. If a build fails, nothing is published and the next run tries again. Changes in this repository do not rebuild a release, except when you start the workflow by hand and choose "release".

All platforms of a release are built with the same fixed versions. The file `sources.txt` in the release lists them, and the check compares with it. Updated packages of the base distributions do not start a build. To include them, start the workflow by hand and choose "release" or "continuous". "Manual compile platform" builds a single platform without publishing it, the result is attached to the workflow run.

### Repeating the build of a release
A build is repeatable: the same versions result in identical AppImages. So anyone can check that a release was built from the sources it names. Download `sources.txt` from the release, then:
```
git checkout $(sed -n 's/^BUILDER_COMMIT=//p' sources.txt)
INPUTS=sources.txt ./compile x86_64
sha256sum output/*.AppImage
```
Compare the result with `SHA256SUMS` of the release. The files there have the platform in their name.

Some versions are always the same and are changed by a commit in this repository:
- SDL, libdecor and Xen (for libvhd), in the [Dockerfile](docker/Dockerfile)

Others are the latest ones in a normal build. For a release, the workflow looks them up once with [resolve-inputs.sh](docker/resolve-inputs.sh) and writes them to `sources.txt`:
- the macemu source (a tag and its commit)
- the base images of the platforms (digest)
- the packages of the distributions (date of a snapshot from [snapshot.ubuntu.com](https://snapshot.ubuntu.com/) or [snapshot.debian.org](https://snapshot.debian.org/))
- linuxdeploy and the AppImage runtime (latest release with a date, and its checksum). A normal build uses their "continuous" versions.
- the script which checks the AppImage directory (pkg2appimage, commit)

The build uses the time of the macemu commit as the current time, also for the files in the AppImage. The build date shown by the emulators is therefore the date of their source.

### Tests
SheepShaver builds end with a few automated tests from [docker/build/tests](docker/build/tests). If one fails, the build stops without producing output, and the build log contains lines starting with `FAILED`.

- `jit-test.sh` runs about 260 to 380 PowerPC instruction cases through the JIT and the interpreter and compares the results. It runs for each SheepShaver binary. Platforms without JIT (aarch64) skip it.
- `app-test.sh` unpacks the finished AppImage and checks that the binaries load, that the bundled Python and Tk work, that the launcher restores system settings, and that each choice and option starts the right binary. The dialog, the administrator prompt and the emulator are replaced with stand-ins.

They do not boot Mac OS or open a window, so try a new build before relying on it. BasiliskII has no tests. `SKIP_TESTS=y` builds without the tests.

### Build stages
The Dockerfile uses [multiple stages](https://docs.docker.com/build/building/multi-stage/). podman builds independent stages at the same time.

The stage "buildenv" prepares all build dependencies, stages "buildenv-basilisk2" and "buildenv-sheepshaver" compile and package to "/output" inside the image. For x86_64, the stage "sheepshaver-lowmem-y" compiles a second SheepShaver binary with low memory redirection, which "buildenv-sheepshaver" adds to the AppImage. The stages "basilisk2", "sheepshaver" and "combined" reduce the image to the contents of "/output". The script `compile` passes options so the build process will extract the final image to the host directory ./output.

