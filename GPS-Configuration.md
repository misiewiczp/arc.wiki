My GPS receiver is UART_GPS_NEO-7M-C_(B) 
https://www.waveshare.com/wiki/UART_GPS_NEO-7M-C_(B)

I wanted to:
* change default Baud Rate from 9600 to 115200 - to minimize latency on data transfer
* limit amount of NMEA messages (left only GPMRC)
* increase frequency of NMEA messages (from 1Hz to 5Hz)
* disable input messages to GPS to be only in UBX - otherwise @RPI I received lots of NMEA errors *58 - probably related to some issues with serial connection

My desktop computer is Ubuntu 18.04, and software supporting GPS is u-center from Waveshare.

So I had to:
* install WineHQ - I followed https://vitux.com/how-to-install-wine-on-ubuntu/
* install U-Center 19.06 from https://www.u-blox.com/en/product/u-center
* connect GPS receiver via USB-UART cable - https://botland.com.pl/pl/konwertery-usb-uart-rs232-rs485/3727-przejsciowka-usb-na-przewody-zenskie-z-konwerterem-usb-uart-pl2303.html

After connection the GPS receiver was available at /dev/ttyUSB0 .

To access this device from u-center I had to change permissions (chmod 777 /dev/ttyUSB0) - it has to be done everytime USB cable is reconnected.

Eventually, it seems that configuration is not saved on the GPS device, so I have to reconfigure it everytime I try to use it - I made a python script using UBX protocol to change all the settings: https://github.com/misiewiczp/arc/blob/master/ctrl.app/src/sensor/gps_config.py


