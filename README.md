# livecd-rootfs Custom Ubuntu Server ISO Build

This repository contains a customized `livecd-rootfs` flow for building an
Ubuntu Server live ISO that boots and installs a custom `6.6.46` kernel.

This branch is not a generic kernel-selection framework. The kernel version
`6.6.46` is hardcoded in multiple hooks, so changing the kernel version later
requires updating several files rather than flipping a single variable.

## Overview

The build still uses the standard `livecd-rootfs` entrypoints:

- `live-build/auto/config`
- `live-build/auto/build`

The custom behavior is implemented by these Ubuntu Server hooks:

- `live-build/ubuntu-server/hooks/03-kernel-metapkg.chroot_early`
- `live-build/ubuntu-server/hooks/04-kernel-bits.binary`
- `live-build/ubuntu-server/hooks/06-custom-kernel.chroot`
- `live-build/ubuntu-server/hooks/07-remove-unwanted-kernel.chroot`
- `live-build/ubuntu-server/hooks/07-generate-iso-pool.binary`
- `live-build/ubuntu-server/hooks/08-make-iso.binary`

At a high level, the flow does the following:

1. Builds the normal layered Ubuntu Server live image.
2. Forces the installer environment to use `linux-image-6.6.46`.
3. Installs custom kernel packages from a local package source.
4. Removes unwanted archive kernels from the installer layer.
5. Generates a signed on-ISO apt pool containing the custom kernel packages.
6. Repackages the final ISO as `livecd.<project>.6.6.46.emmc.iso`.

## Prerequisites

Build on an Ubuntu host and install the packages needed by the documented
workflow and the custom ISO hooks:

```bash
sudo apt install \
  live-build \
  dpkg-dev \
  apt-utils \
  gnupg \
  squashfs-tools \
  initramfs-tools-core \
  xorriso \
  wget \
  curl \
  python3 \
  lsb-release \
  debootstrap \
  germinate \
  distro-info \
  rsync
```

These packages cover the commands used directly in this README, including
`lb`, `dpkg-buildpackage`, `dpkg-scanpackages`, `apt-ftparchive`, `gpg`,
`unsquashfs`, `mksquashfs`, `unmkinitramfs`, `xorriso`, `lsb_release`,
and `python3 -m http.server`.

## Prepare Custom Kernel Packages

The custom hooks support two package sources:

1. `KERNEL_DEB_REPO_DIR` pointing at a directory containing the kernel `.deb`
   files.
2. A local HTTP apt repository served from `http://127.0.0.1:8080`.

If you want to use the local HTTP repository path, prepare it like this from
the directory that contains your custom kernel `.deb` files:

```bash
mkdir repo
cp ../*.deb repo/
cd repo
dpkg-scanpackages . /dev/null > Packages
gzip -k Packages
python3 -m http.server 8080
```

Keep that HTTP server running while `lb build` is executing.

The custom install hook writes the local source inside the chroot and installs
the hardcoded kernel packages:

```14:20:live-build/ubuntu-server/hooks/06-custom-kernel.chroot
echo "deb [trusted=yes] http://127.0.0.1:8080 ./" \
    > /etc/apt/sources.list.d/custom.list

apt update
apt install -y \
    linux-image-6.6.46 \
    linux-headers-6.6.46
```

## Build livecd-rootfs First

Before building the ISO, build the customized `livecd-rootfs` package itself
from this repository:

```bash
dpkg-buildpackage -us -uc -b
```

This step is important because the later ISO build flow copies the installed
files from `/usr/share/livecd-rootfs/` rather than running directly inside the
source tree.

After the package build finishes, make sure your customized package is the one
available under `/usr/share/livecd-rootfs/`.

## Prepare A Build Workspace

The closest in-tree example of canonical `livecd-rootfs` usage is
`debian/tests/default-bootstraps`, which runs `lb config` first and then
`lb build` with the expected environment, after first copying
`/usr/share/livecd-rootfs/live-build/auto` into a fresh working directory.

Create a separate build directory for the ISO build:

```bash
mkdir -p ~/livecd-rootfs-build
cd ~/livecd-rootfs-build
cp -a /usr/share/livecd-rootfs/live-build/auto .
```

For this custom Ubuntu Server ISO flow, set the environment like:

```bash
export PROJECT=ubuntu-server
export SUBPROJECT=live
export SUITE="$(lsb_release -c -s)"
export ARCH=arm64
export NOW="$(date +%Y%m%d)"
export BINARYFORMAT=iso-hybrid
```

If you want to use a local directory instead of the HTTP server for your custom
kernel packages, also export:

```bash
export KERNEL_DEB_REPO_DIR=/absolute/path/to/kernel-debs
```

Then run the build from that workspace:

```bash
lb clean --purge
lb config
lb build
```

If you prefer a one-shot invocation, the pattern used by
`debian/tests/default-bootstraps` is:

```bash
mkdir -p ~/livecd-rootfs-build
cd ~/livecd-rootfs-build
cp -a /usr/share/livecd-rootfs/live-build/auto .

env PROJECT="$PROJECT" \
    SUBPROJECT="$SUBPROJECT" \
    SUITE="$SUITE" \
    ARCH="$ARCH" \
    NOW="$NOW" \
    BINARYFORMAT="$BINARYFORMAT" \
    lb clean --purge

env PROJECT="$PROJECT" \
    SUBPROJECT="$SUBPROJECT" \
    SUITE="$SUITE" \
    ARCH="$ARCH" \
    NOW="$NOW" \
    BINARYFORMAT="$BINARYFORMAT" \
    lb config

env PROJECT="$PROJECT" \
    SUBPROJECT="$SUBPROJECT" \
    ARCH="$ARCH" \
    NOW="$NOW" \
    BINARYFORMAT="$BINARYFORMAT" \
    lb build
```

## Custom ISO Flow

### 1. Force The Installer Kernel

`03-kernel-metapkg.chroot_early` writes `linux-image-6.6.46` into
`/run/kernel-meta-package` so the installer chooses the custom kernel instead of
the default archive kernel.

### 2. Install The Custom Kernel

`06-custom-kernel.chroot` adds the local apt source and installs:

- `linux-image-6.6.46`
- `linux-headers-6.6.46`

### 3. Remove Unwanted Archive Kernels

`07-remove-unwanted-kernel.chroot` purges `6.8*` and `6.17*` kernel packages
from the installer layer and removes generic metapackages so the target system
does not drift back to stock archive kernels.

### 4. Export Kernel And Initrd Artifacts

`04-kernel-bits.binary` extracts the generated installer kernel and initrd into
top-level build artifacts named like:

- `livecd.<project>.kernel-<flavor>`
- `livecd.<project>.initrd-<flavor>`

### 5. Build The On-ISO Apt Pool

`07-generate-iso-pool.binary` runs during the netboot pass and:

- collects non-kernel packages from germinate output
- filters out archive kernel packages
- downloads the required archive packages
- adds the custom `6.6.46` kernel `.deb` files
- creates a signed apt repository under `iso-pool-staging/`
- injects the generated apt key into the squashfs images

### 6. Repack The Final ISO

`08-make-iso.binary` depends on the apt pool staging output:

```57:60:live-build/ubuntu-server/hooks/08-make-iso.binary
if [ ! -d iso-pool-staging/pool ] || [ ! -d iso-pool-staging/dists ]; then
    echo "iso-pool-staging missing; run 07-generate-iso-pool.binary first" >&2
    exit 1
fi
```

It then assembles a fresh ISO tree and produces the final image:

```106:107:live-build/ubuntu-server/hooks/08-make-iso.binary
dest="${PWD}/livecd.${PROJECT}.6.6.46.emmc.iso"
efi_img="chroot/usr/share/${cd_boot_pkg}/images/boot/grub/efi.img"
```

## Expected Output Files

The most important build outputs are:

- `livecd.ubuntu-server.6.6.46.emmc.iso`
- `livecd.ubuntu-server.kernel-generic`
- `livecd.ubuntu-server.initrd-generic`

Depending on architecture, passes, and flavor selection, you will also see
other standard layered artifacts such as:

- `livecd.ubuntu-server.<pass>.squashfs`
- `livecd.ubuntu-server.<pass>.manifest`
- `livecd.ubuntu-server.<pass>.size`
- `livecd.ubuntu-server.manifest`
- `livecd.ubuntu-server.install-sources.yaml`

Temporary or helper outputs generated during the build include:

- `iso-pool-staging/`
- `config/iso-pool-keyring.gpg`

## Validation

### Validate Build Artifacts

After `lb build` completes, verify that the key output files exist:

```bash
ls -lh livecd.ubuntu-server.6.6.46.emmc.iso
ls -lh livecd.ubuntu-server.kernel-* livecd.ubuntu-server.initrd-*
```

### Validate The ISO Apt Pool

Check that the generated apt repository is populated and that the custom kernel
packages were copied into it:

```bash
ls iso-pool-staging/pool/ | grep 'linux-.*6.6.46'
find iso-pool-staging/dists -name Packages.gz -size +0
```

If you used the HTTP repository path, also confirm the local server was serving
the `.deb` files during the build.

### Validate The Boot Menu

Boot the ISO and verify that GRUB shows the custom menu entry:

- `Try or Install Ubuntu Server(6.6.46 EMMC)`

That menu entry is generated directly by `08-make-iso.binary`.

### Validate The Installer Kernel

In the live installer environment, verify that the custom kernel is selected:

```bash
uname -r
cat /run/kernel-meta-package
```

You should see the installer using the `6.6.46` kernel path, and
`/run/kernel-meta-package` should point to `linux-image-6.6.46`.

### Validate The Installed System

After installation completes, verify the target system also uses the custom
kernel:

```bash
uname -r
dpkg -l | grep 'linux-image-6.6.46'
dpkg -l | grep 'linux-headers-6.6.46'
```

If needed, also check that unwanted stock kernels such as `6.8*` or `6.17*`
were not pulled back in by mistake.
