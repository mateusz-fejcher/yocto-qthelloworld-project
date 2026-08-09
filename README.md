# Yocto Qt Hello World — Raspberry Pi 4B

Custom Yocto (Scarthgap) image for Raspberry Pi 4B, running a fullscreen Qt6/QML app automatically on boot via EGLFS.

## Prerequisites

- Ubuntu 24.04 (WSL2 or native) - see Scarthgap's [system requirements](https://docs.yoctoproject.org/scarthgap/ref-manual/system-requirements.html)

- Refresh the package index first:
```
  sudo apt update
```
  (Optionally, `sudo apt upgrade`)

- Install required host packages:
```
  sudo apt install build-essential chrpath cpio debianutils diffstat file gawk gcc git \
  iputils-ping libacl1 liblz4-tool locales python3 python3-git python3-jinja2 python3-pexpect \
  python3-pip python3-subunit socat texinfo unzip wget xz-utils zstd
```

- Generate and set the `en_US.UTF-8` locale (needed for the bitbake server to start):
```
  sudo locale-gen en_US.UTF-8
  sudo update-locale
```

## 1. Clone this repository and its submodules

```
git clone https://github.com/mateusz-fejcher7/yocto-qthelloworld-project.git
cd yocto-qthelloworld-project
git submodule update --init --recursive
```
This fetches Poky, meta-raspberrypi, meta-openembedded, and meta-qt6 at the exact pinned commits used in this project.

## 2. Set up the build environment

```
cd poky
source oe-init-build-env
```
This creates `build/` and sets up `PATH` so `bitbake` and related commands are available. Note: this must be re-run (`source oe-init-build-env`) in every new terminal session, from inside the `poky` directory.

## 3. Restore the saved local.conf

From `poky/build`:
```
cp ../../config/local.conf conf/local.conf
```
`oe-init-build-env` generates a fresh template `local.conf` by default — this replaces it with the actual configuration used for this project (MACHINE, `DISTRO_FEATURES:remove = "x11"` for EGLFS, image packages, cache paths).

## 4. Add the layers

Rather than committing a `bblayers.conf` with hardcoded paths (which breaks the moment the repo is cloned into a different location or by a different user), the layers are added fresh using `bitbake-layers`, which correctly resolves paths relative to wherever you actually run it. Run these from `poky/build` (after having sourced `oe-init-build-env` as in step 2):

```
bitbake-layers add-layer ../../meta-raspberrypi
bitbake-layers add-layer ../../meta-openembedded/meta-oe
bitbake-layers add-layer ../../meta-openembedded/meta-python
bitbake-layers add-layer ../../meta-qt6
bitbake-layers add-layer ../../meta-qthelloworld
```

(The `../../` accounts for being two directories deep — `poky/build` — relative to the repo root where these layer folders actually live, as siblings of `poky` itself.)

Verify with:
```
bitbake-layers show-layers
```
You should see `raspberrypi`, `openembedded-layer`, `meta-python`, `qt6-layer`, and `qthelloworld` listed alongside the core Poky layers.

## 5. Build the image

```
bitbake core-image-minimal
```
First build will take a while (compiling Qt6 from source, among other things). Subsequent builds are much faster thanks to `sstate-cache`.

## 6. Flash to SD card

Output image will be at:
```
tmp/deploy/images/raspberrypi4-64/core-image-minimal-raspberrypi4-64.rootfs-<timestamp>.wic.bz2
```
Flash with Raspberry Pi Imager, balenaEtcher, or similar (select "custom image").
