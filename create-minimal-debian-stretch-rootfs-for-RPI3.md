Debian (Stretch or upper)/Ubuntu (16.04 or upper) Host

Install required package

```shell
$ sudo apt-get install qemu-user-static binfmt-support debootstrap
```

Build image using debootstrap, find mirror here: <[Debian mirror](https://www.debian.org/mirror/list-full)>, for example, http://ftp.cn.debian.org/debian

```shell
$ cd <working dir>
$ sudo debootstrap --foreign \
--no-check-gpg \
--include=ca-certificates \
--arch=armhf jessie rootfs <Debian mirror>
$ sudo cp $(which qemu-arm-static) rootfs/usr/bin
$ sudo chroot rootfs/ /debootstrap/debootstrap \
--second-stage --verbose
```

Add the debian mirror used to /etc/apt/sources.list

```shell
$ sudo sh -c 'echo deb <Debian mirror> jessie main > rootfs/etc/apt/sources.list'
```
Configure Debian
Edit /etc/hostname

```shell
$ sudo sh -c 'echo bithollow > rootfs/etc/hostname'
```

Edit /etc/hosts

```shell
$ sudo sh -c 'echo 127.0.0.1\\tbithollow >> rootfs/etc/hosts'
```

Edit network interface

```shell
$ sudo sh -c 'cat > rootfs/etc/network/interfaces << EOF
# interfaces(5) file used by ifup(8) and ifdown(8)
# Include files from /etc/network/interfaces.d:
source-directory /etc/network/interfaces.d

# The loopback network interface
auto lo
iface lo inet loopback

# The primary network interfaces
allow-hotplug enp0s3
iface enp0s3 inet manual

auto wlp3s0 
iface wlp3s0 inet manual
EOF
'
```

Edit /etc/fstab

```shell
$ sudo mkdir -p rootfs/boot/firmware
$ sudo sh -c 'cat > rootfs/etc/fstab << EOF
proc /proc proc defaults 0 0
/dev/mmcblk0p1 /boot/firmware vfat defaults 0 0
EOF
'
```

Create /etc/resolv.conf

```shell
$ sudo cp /etc/resolv.conf rootfs/etc
```

Chroot

```shell
$ sudo chroot rootfs /bin/bash
```

Set locale to ignore warnings

```shell
# LC_ALL=C
# LANGUAGE=C
# LANG=C
```

Install required packages

```shell
# apt-get update
# apt-get install --no-install-recommends locales sudo bc ssh ntpdate gettext autoconf wpasupplicant
```

Cleanup Apt cache

```shell
# apt-get clean
```

Create bithollow group

```shell
# addgroup bithollow
# addgroup root bithollow
```

Create new user

```shell
# adduser bit
# usermod -a -G bithollow,sudo bit
```

Set I2C High-Speed mode (400KHz)

```shell
# echo options i2c_bcm2708 baudrate=409600 > /etc/modprobe.d/i2c.conf
```

Exit chroot

```shell
# exit
```

Cleanup QEMU

```shell
$ sudo rm rootfs/usr/bin/qemu-arm-static
```

This rootfs will let your RPI3 take the advantages of armv7hf. For cross compiling of RPI3 software in your host machine, please create a full copy of the minimum rootfs directory, after that, we can chroot to the copy and install more packages without polluting the rootfs directory for creating sd card. For example,

```shell
$ sudo cp -a rootfs cross-compile-rootfs
$ sudo cp $(which qemu-arm-static) cross-compile-rootfs/usr/bin
$ sudo chroot cross-compile-rootfs
# su bit
$ sudo apt-get install build-essential ncurses-dev bc file tree
$ cd $BITHOLLOW/linux
$ make ARCH=arm O=build XXX_defconfig
$ ...
```