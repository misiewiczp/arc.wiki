I decided to have a low-cost try&fry Raspberry Pi to handle some electrical issues that I faced.

This page is a short overview of how I prepared Raspberry Pi Zero (no Wifi, no Headers).

In general you need to buy:
* [Raspberry Pi Zero](https://botland.com.pl/pl/moduly-i-zestawy-raspberry-pi-zero/5215-raspberry-pi-zero-v13-512mb-ram.html) - I bought the one without headers and Wifi hoping to develop some new skills in soldering
* [USB-To-TTL converter](https://botland.com.pl/pl/konwertery-usb-uart-rs232-rs485/3727-przejsciowka-usb-na-przewody-zenskie-z-konwerterem-usb-uart-pl2303.html) - it has to be 3.3V on Rx/Tx, otherwise you will fry your RPI Zero
* [MicroSD Card](https://botland.com.pl/pl/karty-pamieci-microsd-sd/2123-karta-pamieci-goodram-m1aa-microsd-16gb-60mbs-uhs-i-klasa-10-z-adapterem-5908267913208.html)

I also used:
* my Windows laptop to create bootable SD card
* my RPI 3 B+ to 
* * connect over Serial link and reconfigure RPI Zero (as my Usb-To-TTL converter did not work on Windows 10)
* * serve as Internet router to RPI Zero, after configuration of PPP daemon


The basic steps are mostly described over the Internet:
* Download and install Raspbian Image on MicroSD card
* * https://www.raspberrypi.org/documentation/installation/installing-images/windows.md
* Connect using Serial console
* * https://learn.adafruit.com/raspberry-pi-zero-creation/overview
* Share Internet connection
* * https://www.raspberrypi.org/magpi/share-internet-to-the-raspberry-pi-zero/

A couple of things to remember though:
* You don't have Internet connection on RPI Zero, so it is impossible to download required PPP packages - you have to copy them to MicroSD when preparing it - I used "apt download libpcap0.8 ppp" command on RPI 3 (not as root) and copied them via WinSCP onto "/boot" partition of SD Card (only this one is accessible from Windows)
* If you mess up something with "cmdline.txt" you will not be able to connect to your RPI Zero (you will have to edit this file from Windows)
* It was important to execute "iptables -t nat -A POSTROUTING -o wlan0 -j MASQUERADE" at the end, in order for RPI 3 to actually route packages

* 
