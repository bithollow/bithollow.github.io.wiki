This wiki page asumes you have a file structure like:

    $BITHOLLOW/
    `-- image
        |-- mnt
        |   |-- firmware
        |   `-- root
        `-- rootfs

'rootfs' has been prepared as in <[create minimal debian rootfs](https://github.com/bithollow/docs/wiki/create-minimal-debian-rootfs)>

```shell
$ cd $BITHOLLOW
$ mkdir -p image/{mnt/{firmware,root},rootfs}
$ cd image
$ ../tools/mksd2.sh
```

If no error occurred, you should see the binary image 'rpi.img.bz2'.

Insert a SD card(all data exists on this card will be erased), assume it is /dev/mmcblk0

```shell
$ sudo sh -c 'bzcat rpi.img.bz2 > /dev/mmcblk0'
```

Now plug this card into RPI2 and boot.

Post install

Config locale and timezone

```shell
$ sudo dpkg-reconfigure locales
$ sudo dpkg-reconfigure tzdata
```