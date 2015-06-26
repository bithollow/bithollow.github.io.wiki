To enable SoftAP on TP-Link TL-WN725N, we need "hostapd" + "DHCP server".

For "DHCP server", there are several choices like isc-dhcp-server, udhcpd and etc.

For "hostapd", a [special version of hostapd(wpa_supplicant_hostapd-0.8)](https://github.com/bithollow/tools/blob/master/wpa_supplicant_hostapd-0.8_rtw_20120803.zip) uses driver "rtl871xdrv" is necessary. 

---------------------------------------------------------------------------------------------------------

Following is the detailed steps:

$sudo apt-get update
$sudo apt-get install hostapd isc-dhcp-server

(You may need to sudo apt-get update if the Pi can't seem to get to the apt-get repositories)

![Step1](https://learn.adafruit.com/assets/9021)

(text above shows udhcpd but that doesnt work as well as isc-dhcp-server, still, the output should look similar)
















Basically, following page will guide you to install & config DHCP server and hostapd.
https://learn.adafruit.com/setting-up-a-raspberry-pi-as-a-wifi-access-point/install-software

And, following page explained why the special hostapd(wpa_supplicant_hostapd-0.8) is needed. 
https://gutspot.com/2013/01/30/%E7%94%A8raspberry-pi%E5%88%B6%E4%BD%9C%E6%97%A0%E7%BA%BF%E8%B7%AF%E7%94%B1%E8%BF%87%E7%A8%8B%E7%9A%84%E6%9C%AD%E8%AE%B02-%E7%BC%96%E8%AF%918188eu%E8%8A%AF%E7%89%87%E7%9A%84%E6%97%A0%E7%BA%BF%E7%BD%91/





Appendix: 

http://www.rpiblog.com/2012/12/turn-raspberry-pi-into-wireless-access.html

http://www.daveconroy.com/turn-your-raspberry-pi-into-a-wifi-hotspot-with-edimax-nano-usb-ew-7811un-rtl8188cus-chipset/

https://seravo.fi/2014/create-wireless-access-point-hostapd

https://w1.fi/cgit/hostap/plain/hostapd/hostapd.conf