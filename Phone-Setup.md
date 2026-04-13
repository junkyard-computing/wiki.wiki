# Phone Setup

How phones in the junkyard cluster are provisioned. The process installs postmarketOS on top of the Android-source kernel, then layers in userland Mali GPU drivers compiled under an ARM NDA.

**Devices:** Google Pixel 6A (bluejay), Google Pixel Fold

**Command prefix conventions:**
- `$` — runs on the technician machine (x86_64 Linux)
- `#` — runs as root on the phone

**References:**
- [Porting postmarketOS to the Pixel 6A (Gabriel Marcano, Apr 2023)](https://gabriel.marcanobrady.family/blog/2023/04/24/porting-postmarketos-to-the-pixel-6a/)
- [Building the Android-source kernel (Notion)](https://www.notion.so/Building-the-android-source-kernel-1cd86fd69b8a80b7875ed7729fdf4ee1)

---

## 1. Unlock the Bootloader

Enable OEM unlocking in Android developer options, then:

```bash
$ adb reboot bootloader
$ fastboot flashing unlock
```

---

## 2. Install pmbootstrap

Follow the [postmarketOS wiki](https://wiki.postmarketos.org/wiki/Pmbootstrap) for your distro. Version 1.52 or greater is required.

```bash
$ pmbootstrap init
```

Key answers for Pixel 6A:

| Prompt | Value |
|--------|-------|
| Vendor | `google` |
| Codename | `bluejay` |
| Architecture | `aarch64` |
| Release year | `2022` |
| Chassis | `handset` |
| Flash method | `fastboot` |

> The pmbootstrap working directory must be on a Linux filesystem (ext4, BTRFS, etc.). NTFS/FAT32/exFAT will not work.

### Use the custom pmaports fork

The upstream pmaports may not have the bluejay patches. Switch to the working fork:

```bash
$ cd ~/.local/var/bluejay/cache_git/pmaports
$ git clean -f device/testing/linux-google-bluejay/ device/testing/device-google-bluejay/
$ git remote set-url origin https://gitlab.com/gemarcano/pmaports.git
$ git remote add upstream https://gitlab.com/postmarketOS/pmaports.git
$ git fetch
$ git fetch upstream
$ git checkout google-bluejay
```

Build and install:

```bash
$ pmbootstrap build device-google-bluejay
$ pmbootstrap install
```

---

## 3. Build the Android-Source Kernel

The phones currently run branch **`android-gs-felix-5.10-android14-qpr3`**.

Download the source:

```bash
$ repo init -u https://android.googlesource.com/kernel/manifest -b android-gs-felix-5.10-android14-qpr3
$ repo sync
```

Create a new kernel config:

```bash
$ cd aosp
$ CC=clang ARCH=arm64 LLVM=1 make gki_defconfig
```

Edit the config interactively:

```bash
$ CC=clang ARCH=arm64 LLVM=1 make nconfig
```

Save the config:

```bash
$ CC=clang ARCH=arm64 LLVM=1 make savedefconfig
$ CC=clang ARCH=arm64 LLVM=1 make mrproper
```

Build (run from the parent folder, not `aosp/`):

```bash
$ ENABLE_STRICT_KMI=0 BUILD_AOSP_KERNEL=1 ./build_felix.sh
```

Output files land in `out/mixed/dist/`.

> To directly modify `gki_defconfig`, remove the check in `private/gs-google/build.config.gki`.

---

## 4. Get the Required Tools

The Pixel 6A bootloader requires AVB-signed boot images. Clone both tools:

```bash
$ git clone https://android.googlesource.com/platform/system/tools/mkbootimg
$ git clone https://android.googlesource.com/platform/external/avb
```

---

## 5. Unpack the Stock Boot Images

Extract the kernel and modules from the stock boot image:

```bash
$ BOOT_IMG_DEST=unpacked-boot
$ ./mkbootimg/unpack_bootimg.py --boot_img boot.img --out "$BOOT_IMG_DEST"
```

Extract the vendor boot ramdisk (contains kernel modules):

```bash
$ VENDOR_BOOT_IMG_DEST=unpacked-vendor-boot
$ ./mkbootimg/unpack_bootimg.py --boot_img vendor_boot.img --out "$VENDOR_BOOT_IMG_DEST"
$ cd "$VENDOR_BOOT_IMG_DEST"
$ mkdir 00 01
$ lz4 -cd vendor_ramdisk00 | cpio -iv0 -D ./00
$ lz4 -cd vendor_ramdisk01 | cpio -iv0 -D ./01
$ cd ../
```

The second ramdisk (`01`) contains the modules needed at boot.

---

## 6. Build the Custom Initramfs

Extract the postmarketOS initramfs:

```bash
$ file ~/.local/var/bluejay/chroot_rootfs_google-bluejay/boot/initramfs
$ mkdir pmos-initramfs
$ gzip -cd ~/.local/var/bluejay/chroot_rootfs_google-bluejay/boot/initramfs | cpio -iv -D ./pmos-initramfs
```

Identify the kernel version and copy modules:

```bash
$ KERNEL_VERSION=$(strings "$BOOT_IMG_DEST"/kernel | grep -m1 -Po "5\.10.\*? ")
$ mkdir -p pmos-initramfs/lib/modules/$KERNEL_VERSION
$ cp -ra $VENDOR_BOOT_IMG_DEST/01/lib/modules/* pmos-initramfs/lib/modules/$KERNEL_VERSION
```

> **Important:** On the Pixel 6A, modules must load in a specific order or the kernel will hang. The modules from the stock vendor ramdisk have the correct order baked in.

Repack the initramfs:

```bash
$ cd pmos-initramfs
$ find . -print0 | cpio --null -o --format=newc | lz4 -l --best > ../postmarket_initramfs.cpio.lz
$ cd ../
$ ./mkbootimg/mkbootimg.py \
    --kernel "$BOOT_IMG_DEST"/kernel \
    --ramdisk ./postmarket_initramfs.cpio.lz \
    --header_version 4 \
    -o pmos_bootimg.bin \
    --pagesize 4096 \
    --os_version 13.0.0 \
    --os_patch_level 2022-03
```

---

## 7. Sign the Boot Image (AVB)

Generate a signing key:

```bash
$ openssl genrsa -out foobar.key 4096
$ openssl rsa -in foobar.key -pubout -out foobar.key.pub
```

Sign:

```bash
$ ./avb/avbtool.py add_hash_footer \
    --dynamic_partition_size \
    --image pmos_bootimg.bin \
    --key foobar.key \
    --prop com.android.build.boot.fingerprint:'google/bluejay/bluejay:12/SD2A.220601.004.B2/8852801:user/release-keys' \
    --prop com.android.build.boot.os_version:'13' \
    --prop com.android.build.boot.security_patch:'2022-06-01' \
    --algorithm 'SHA256_RSA4096' \
    --rollback_index 1654041600 \
    --partition_name boot
```

---

## 8. Flash to the Device

> **Back up first.** Back up the existing `boot` and `super` partitions before flashing. Restoring the `super` partition has not been tested.

```bash
$ adb reboot bootloader
$ fastboot flash boot pmos_bootimg.bin
$ pmbootstrap flasher flash_rootfs --partition super
```

---

## 9. Enable KVM (pKVM)

```bash
$ fastboot oem pkvm enable
```

---

## 10. Userland Mali GPU Drivers

The Mali GPU drivers (userland) were compiled from source obtained under an ARM NDA. These are **not redistributable**.

<!-- TODO: add build steps, driver version, and any required env vars or install paths -->

---

## Post-Setup

SSH access over USB ethernet:

```bash
$ ssh user@172.16.42.1
```

If `/dev/ptmx` is missing (needed for PTY/TTY):

```bash
$ sudo mknod /dev/ptmx c 5 2
```

This must be re-run on every reboot.

### Debugging

Enable UART over USB-C (requires a 1.8V UART adapter on the SBU pins, 115200 baud 8-N-1):

```bash
$ fastboot oem uart enable
```

Enable a debug shell in initramfs and telnet in:

```bash
$ pmbootstrap initfs hook_add debug-shell
# telnet 172.16.42.1 23
```

Reset all pmbootstrap chroots:

```bash
$ pmbootstrap zap
```
