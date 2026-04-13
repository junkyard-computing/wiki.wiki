# KVM Linux on Android (Legacy)

> **This method is no longer in use.** It has been superseded by the current Kubernetes-based setup. Documented here for historical reference.

Running Ubuntu 22.04 on Android 14 phones using KVM virtualization via `crosvm`. Originally developed on a Pixel 6A (January 2024), then extended to the Pixel Fold with USB-free operation and SSH/Docker support (March 2024).

**Original posts:**
- [Virtual Machines on Android 14 using KVM (Jan 2024)](https://ccrutchf.github.io/2024-01-05-virtual_machines_on_android_14_using_KVM/)
- [(Continued) Virtual Machines on Android 14 using KVM (Mar 2024)](https://ccrutchf.github.io/2024-03-15-continued_virtual_machines_on_android_14/)

**Command prefix conventions:**
- `$` — runs on the x86_64 Ubuntu 22.04 technician machine
- `#` — runs as root on the Android phone via `adb shell` or Termux

---

## Prerequisites

### Install dependencies (technician machine)

```bash
$ sudo apt install adb fastboot build-essential debootstrap qemu-user-static
$ rm -rf /usr/local/go && tar -C /usr/local -xzf go1.21.5.linux-amd64.tar.gz
```

Add to `~/.bashrc`:

```bash
export PATH=$PATH:/usr/local/go/bin
```

### Root the device

Root the phone using Magisk. See the [Magisk install guide](https://topjohnwu.github.io/Magisk/install.html).

### Enable KVM (pKVM)

```bash
$ adb reboot bootloader
$ fastboot oem pkvm enable
$ fastboot reboot
```

---

## Build the Kernel

```bash
$ tar -xvf linux-x.x.xx.tar.xz
$ cd linux-x.x.xx
$ make ARCH=arm64 defconfig
```

Enable `CONFIG_VSOCKETS` in the kernel config, then build:

```bash
$ CROSS_COMPILE=aarch64-linux-gnu- make ARCH=arm64 -j 8
```

---

## Cross-compile gVisor Proxy

**For the VM (ARM64 Linux):**

```bash
$ git clone https://github.com/containers/gvisor-tap-vsock gvisor-tap-vsock-arm64
$ cd gvisor-tap-vsock-arm64
$ GOARCH=arm64 make
```

**For the Android host:**

```bash
$ git clone https://github.com/containers/gvisor-tap-vsock gvisor-tap-vsock-android
$ cd gvisor-tap-vsock-android
$ GOOS=android GOARCH=arm64 make
```

---

## Create the Root Filesystem

```bash
$ mkdir vm-host
$ truncate -s 100G vm-host.ext4
$ mkfs.ext4 vm-host.ext4
$ sudo mount vm-host.ext4 vm-host
$ sudo truncate -s 99G ./vm-host/ubuntu-rootfs.ext4
$ sudo mkfs.ext4 ./vm-host/ubuntu-rootfs.ext4
$ sudo mount ./vm-host/ubuntu-rootfs.ext4 ubuntu-rootfs
$ sudo debootstrap --arch=arm64 jammy ubuntu-rootfs
```

Set hostname and DNS:

```bash
$ echo "android-vm" | sudo tee ./ubuntu-rootfs/etc/hostname
$ sudo mkdir -p ./ubuntu-rootfs/etc/systemd/resolved.conf.d/
$ sudo vim ./ubuntu-rootfs/etc/systemd/resolved.conf.d/dns_servers.conf
```

`dns_servers.conf`:
```ini
[Resolve]
DNS=8.8.8.8 1.1.1.1
```

Create a user and copy gVisor binaries:

```bash
$ sudo chroot ./ubuntu-rootfs /bin/bash
$ useradd -m -g sudo <username>
$ passwd <username>
$ chsh -s /bin/bash <username>
$ exit

$ sudo mkdir -p ./ubuntu-rootfs/gvisor-tap-vsock
$ sudo cp -r ./gvisor-tap-vsock-arm64/bin/* ./ubuntu-rootfs/gvisor-tap-vsock
$ sudo mkdir -p ./vm-host/gvisor-tap-vsock
$ sudo cp -r ./gvisor-tap-vsock-android/bin/* ./vm-host/gvisor-tap-vsock

$ sudo umount ./ubuntu-rootfs
$ sudo umount ./vm-host
```

---

## Extended Setup (March 2024 — Pixel Fold, USB-free)

These steps enable the VM to run without a USB connection, with SSH access and Docker support.

### Install Kernel Modules into the VM

```bash
$ sudo mount kvm/vm-host.ext4 vm-host
$ sudo mount ./vm-host/ubuntu-rootfs.ext4 ubuntu-rootfs

$ cp -r linux ./ubuntu-rootfs
$ chroot ./ubuntu-rootfs /bin/bash
$ apt install build-essential
$ cd /linux
$ make install
$ cd /
$ apt remove build-essential
$ rm -rf /linux
$ exit
```

### Start the Network Proxy at Boot

Create `/lib/systemd/system/gvisor-network-proxy.service` inside the rootfs:

```ini
[Unit]
Description=gvisor network proxy
After=network.target

[Service]
ExecStart=/gvisor-tap-vsock/gvforwarder
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

Enable the service:

```bash
$ sudo chroot ./ubuntu-rootfs /bin/bash
$ systemctl enable gvisor-network-proxy
$ exit
```

### Android Launch Scripts

Download `curl-aarch64` from [moparisthebest/static-curl](https://github.com/moparisthebest/static-curl) and place it in `vm-host/`.

**`start-network.sh`** (place in `vm-host/`):
```sh
#! /system/bin/sh

/storage/emulated/0/kvm/vm-host/gvisor-tap-vsock/gvproxy -listen vsock://:1024 -listen unix:///storage/emulated/0/kvm/vm-host/network.sock &
sleep 1
./curl-aarch64 --unix-socket /storage/emulated/0/kvm/vm-host/network.sock http:/unix/services/forwarder/expose -X POST -d '{"local":":22","remote":"192.168.127.2:22"}'
```

**`start-vm.sh`** (place in `vm-host/`):
```sh
#! /system/bin/sh

/apex/com.android.virt/bin/crosvm run --disable-sandbox -p 'init=/sbin/init' --rwroot /storage/emulated/0/kvm/vm-host/ubuntu-rootfs.ext4 /storage/emulated/0/kvm/Image --vsock 3 --mem 10240 --cpus 10
```

Make both executable:

```bash
$ sudo chmod +x ./vm-host/start-network.sh
$ sudo chmod +x ./vm-host/start-vm.sh
```

Unmount:

```bash
$ umount ./ubuntu-rootfs
$ umount ./vm-host
```

---

## Package and Deploy

### Package

```bash
$ mkdir -p kvm/vm-host
$ mv vm-host.ext4 kvm
$ cp ./linux-x.x.xx/arch/arm64/boot/Image kvm
$ tar -cvf kvm.tar.gz ./kvm -I "pigz -9"
```

### Deploy to Phone

```bash
$ adb push kvm.tar.gz /storage/emulated/0
# cd /storage/emulated/0
# tar -xvf kvm.tar.gz
# cd /storage/emulated/0/kvm
# mount vm-host.ext4 vm-host
```

---

## Running the VM

### Initial method (USB connected)

In one terminal, start the network proxy:

```bash
# /storage/emulated/0/kvm/vm-host/gvisor-tap-vsock/bin/gvproxy -debug -listen vsock://:1024 -listen unix:///storage/emulated/0/kvm/vm-host/network.sock
```

In a second terminal, launch the VM:

```bash
# /apex/com.android.virt/bin/crosvm run --disable-sandbox -p 'init=/sbin/init' --rwroot /storage/emulated/0/kvm/vm-host/ubuntu-rootfs.ext4 /storage/emulated/0/kvm/Image --vsock 3 --mem 4096 --cpus 4
# sudo /gvisor-tap-vsock/bin/gvforwarder -debug &
# ping 8.8.8.8
```

### USB-free method (Pixel Fold, via Termux)

Install [Termux from F-Droid](https://f-droid.org/packages/com.termux/), then disconnect USB and run:

```bash
# cd /storage/emulated/0/kvm
# ./vm-host/start-network.sh
# ./vm-host/start-vm.sh
```

### SSH Access

Find the phone's IP in Android Settings, then from the technician machine:

```bash
$ ssh <user>@<phone IP>
```

The VM will be reachable with hostname `android-vm`.
