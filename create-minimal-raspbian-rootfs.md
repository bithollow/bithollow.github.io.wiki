Debian/Ubuntu Host

Install required package

```shell
$ sudo apt-get install qemu qemu-user qemu-user-static \
binfmt-support debootstrap
```

Build image using debootstrap, ind mirror here: <[Raspbian mirror](http://www.raspbian.org/RaspbianMirrors)>

```shell
$ cd <working dir>
$ sudo debootstrap --foreign \
--no-check-gpg \
--include=ca-certificates \
--arch=armhf wheezy rootfs <Raspbian mirror>
$ sudo cp $(which qemu-arm-static) rootfs/usr/bin
$ sudo chroot rootfs/ /debootstrap/debootstrap \
--second-stage --verbose
```

Add the raspbian mirror used to /etc/apt/sources.list

```shell
$ sudo sh -c 'echo deb <Raspbian mirror> wheezy main > rootfs/etc/apt/sources.list'
```
Configure Raspbian
Edit /etc/hostname

```shell
$ sudo sh -c 'echo bithollow >rootfs/etc/hostname'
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
EOF
'
```

Edit /etc/fstab

```shell
$ sudo bash -c 'cat> rootfs/etc/fstab << EOF
proc /proc proc defaults 0 0
/dev/mmcblk0p1 /boot vfat defaults 0 0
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
# apt-get install --no-install-recommends locales sudo bc ssh \
ntp gettext autoconf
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
# sudo rm rootfs/usr/bin/qemu-arm-static
```

To enable serial console, add this line to rootfs/etc/inittab

    T2:23:respawn:/sbin/getty -L ttyAMA0 115200 vt100

