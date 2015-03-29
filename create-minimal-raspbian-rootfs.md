Debian/Ubuntu Host

Install required package

    $ sudo apt-get install qemu qemu-user qemu-user-static \
      binfmt-support debootstrap

Build image using debootstrap, ind mirror here: <[Raspbian mirror](http://www.raspbian.org/RaspbianMirrors)>

    $ cd <working dir>
    $ sudo debootstrap --foreign \
      --no-check-gpg \
      --include=ca-certificates \
      --arch=armhf wheezy rootfs <Raspbian mirror>
    $ sudo cp $(which qemu-arm-static) rootfs/usr/bin
    $ sudo chroot rootfs/ /debootstrap/debootstrap \
      --second-stage --verbose

Add the raspbian mirror used to /etc/apt/sources.list

    $ sudo bash -c 'echo deb <Raspbian mirror> wheezy main > rootfs/etc/apt/sources.list'

Configure Raspbian
Edit /etc/hostname

    $ sudo bash -c 'echo bithollow >rootfs/etc/hostname'

Edit /etc/hosts

`
$ sudo bash -c 'echo -e 127.0.0.1\\tbithollow >> rootfs/etc/hosts'
`

Edit network interface

    $ sudo bash -c 'cat> rootfs/etc/network/interfaces << EOF
      auto lo
      iface lo inet loopback
      auto eth0
      iface eth0 inet dhcp
      EOF
      '
Edit /etc/fstab

    $ sudo bash -c 'cat> rootfs/etc/fstab << EOF
      proc /proc proc defaults 0 0
      /dev/mmcblk0p1 /boot vfat defaults 0 0
      EOF
      '
Create /etc/resolv.conf

    $ sudo cp /etc/resolv.conf rootfs/etc

Chroot

    $ sudo chroot rootfs /bin/bash

Set locale to ignore warnings

    # LC_ALL=C
    # LANGUAGE=C
    # LANG=C

Install required packages

    # apt-get update
    # apt-get install --no-install-recommends locales sudo bc ssh \
      ntp gettext autoconf

Cleanup Apt cache

    # apt-get clean

Create bithollow group

    # addgroup bithollow
    # addgroup root bithollow

Create new user

    # adduser bit
    # usermod -a -G bithollow,sudo bit

Exit chroot

    # exit

Cleanup QEMU

    # sudo rm rootfs/usr/bin/qemu-arm-static

To enable serial console, add this line to rootfs/etc/inittab

    T2:23:respawn:/sbin/getty -L ttyAMA0 115200 vt100

