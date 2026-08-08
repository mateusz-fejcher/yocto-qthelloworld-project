# Yocto Qt Hello World — Raspberry Pi 4B

Custom Yocto (Scarthgap) image for Raspberry Pi 4B, running a fullscreen Qt6/QML app automatically on boot via EGLFS.

## Prerequisites

- Ubuntu 24.04 (WSL2 or native) — see Scarthgap's [system requirements](https://docs.yoctoproject.org/scarthgap/ref-manual/system-requirements.html)
- Required host packages installed:
```
  sudo apt install build-essential chrpath cpio debianutils diffstat file gawk gcc git \
  iputils-ping libacl1 liblz4-tool locales python3 python3-git python3-jinja2 python3-pexpect \
  python3-pip python3-subunit socat texinfo unzip wget xz-utils zstd
```
- `en_US.UTF-8` locale generated:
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
This creates `build/` and sets up `PATH` so `bitbake` and related commands are available. Note: this must be re-run (`source oe-init-build-env`) in every new terminal session.

## 3. Restore the saved configuration

```
cp ../../config/local.conf conf/local.conf
cp ../../config/bblayers.conf conf/bblayers.conf
```
`oe-init-build-env` generates fresh template config files by default — this replaces them with the actual configuration used for this project (MACHINE, layers, DISTRO_FEATURES overrides, image packages, cache paths).

## 4. Build the image

```
bitbake core-image-minimal
```
First build will take a while (compiling Qt6 from source, among other things). Subsequent builds are much faster thanks to `sstate-cache`.

## 5. Flash to SD card

Output image will be at:
```
tmp/deploy/images/raspberrypi4-64/core-image-minimal-raspberrypi4-64.rootfs-<timestamp>.wic.bz2
```
Flash with Raspberry Pi Imager, balenaEtcher, or similar (select "custom image").

## What's included

- **meta-qthelloworld/** — custom layer containing the Qt QML "Hello World" app recipe, cross-compiled and fetched from [QtHelloWorld](https://github.com/mateusz-fejcher7/QtHelloWorld)
- App autostarts on boot via a sysvinit init script, running fullscreen through Qt's EGLFS backend (no X11/Wayland)
