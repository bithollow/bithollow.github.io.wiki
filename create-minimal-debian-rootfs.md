Debian/Ubuntu Host

Install required package

```shell
$ sudo apt-get install qemu qemu-user qemu-user-static \
binfmt-support debootstrap dosfstools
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
$ sudo sh -c 'echo -e 127.0.0.1\\tbithollow >> rootfs/etc/hosts'
```

Edit network interface

```shell
$ sudo sh -c 'cat > rootfs/etc/network/interfaces << EOF
auto lo
iface lo inet loopback
auto eth0
iface eth0 inet dhcp
auto wlan0
iface wlan0 inet manual
EOF
'
```

Refer to [connect to wifi ap](https://gist.github.com/onceme/e31b68bb55e36a53b496) to connect your ap

Edit /etc/fstab

```shell
$ sudo mkdir -p rootfs/boot/firmware
$ sudo bash -c 'cat > rootfs/etc/fstab << EOF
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

Exit chroot

```shell
# exit
```

Cleanup QEMU

```shell
$ sudo rm rootfs/usr/bin/qemu-arm-static
```

Set I2C High-Speed mode (400KHz)

```shell
$ sudo sh -c 'echo options i2c_bcm2708 baudrate=409600 > /etc/modprobe.d/i2c.conf'
```

To enable serial console, add this line to rootfs/etc/inittab (Debian Jessie doesn't need this)

    T2:23:respawn:/sbin/getty -L ttyAMA0 115200 vt100

This rootfs will let your RPI2 take the advantages of armv7hf. For cross compiling of RPI2 software in your host machine, please create a full copy of the minimum rootfs directory, after that, we can chroot to the copy and install more packages without polluting the rootfs directory for creating sd card. For example,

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