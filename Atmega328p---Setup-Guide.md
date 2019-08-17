I decided to use Atmega328p for PWM reading from RC receiver and to use it to output hardware PWM to Motor and Servo. It will also allow for real-time sensor data aquisition - especially interrupt driver like distance meter.

Atmega is connected by SPI to Raspberry PI, so that I can easily re-program it.

If you have bought new Atmega328p, you should verify (and perhaps initialize it). I used several web sites before finally doing it right, one of them was:
https://blog.psla.pl/en/programming-atmega-328p-pu-using-raspberry-pi/

If you have any problems, first:
* Verify you correctly connected all wires, especially don't forget CE0/SS (some sites omit this wire)
* You do not need 16Mhz oscilator if you run @8Mhz
* To program Atmega328p you should put it into reset mode, on Raspberry I executed:
* * gpio -g write 7 0 - reset mode
* * gpio -g mode 7 1 - running mode
* I changed it to run with internal oscilator (8Mhz):
* * avrdude -p m328p -P /dev/spidev0.0 -c linuxspi -b 10000 -U lfuse:w:0xe2:m

To compile programs it is best to install avrdude and avrdude-mk.