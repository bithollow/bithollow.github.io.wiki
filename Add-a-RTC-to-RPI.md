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
  