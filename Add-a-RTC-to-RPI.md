This article assumes you have a DS1307 compatible RTC chip with i2c interface. for instance, DS1339 used on BH board.

First, connect DS1307 to RPI, regarding how to connect the wired pin is out of the scope of this article.
After connection is done, you have to enable rtc-ds1307 kernel module load at boot-up time by

    sudo nano /etc/modules

and, add one line to the end of this file
![rtc0.png](https://github.com/bithollow/bithollow.github.io/blob/master/img/rtc0.png)
Save and reboot.

Verify your wiring by running i2cdetect -y -r 1 at the command line, you should see ID 68 show up -
that's the address of the DS1307!
![rtc1.png](https://github.com/bithollow/bithollow.github.io/blob/master/img/rtc1.png)

Now that we have the module wired up and verified that you can see the module with i2cdetect, we
can set up the module.
Now, execute the following(need to su root):

    echo ds1307 0x68 > /sys/class/i2c-adapter/i2c-1/new_device
  
Now you can check the time which will be read from the DS1307 module:

    hwclock -r -f /dev/rtc1

![rtc3.png](https://github.com/bithollow/bithollow.github.io/blob/master/img/rtc3.png)

If this is the first time the module has been used it will report back Jan 1 2000, and you'll need to set
the time.
The quickest way to set the time on the RPI is to execute the following:

    /usr/bin/ntpdate -b -s -u pool.ntp.org

(note on recent Debian OS insatlls you might need to omit the /usr/bin/ part and just run 'ntpdate -b
-s -u pool.ntp.org')
To validate the date and time were set correctly, execute:

    date
    #or more comprehensively (the RTC value will be inaccurate, we haven't set it yet):
    timedatectl

