# Velux on Raspberry Pi

The goal of this project is to control Velux blindfolds or windows by a Raspberry Pi. For this purpose the project is divided into a hardware part and a software part. The difficulties about Velux is the proprietary RF-protocol which they are using for communication.

## Hardware
The hardware part modifies a Velux KLR100 remote control. This seems to be the cheapest way to access the windows, because the KLR100 is in scope of delivery.
The modification simply connects the buttons of the remote control to an optocouplers. The opposite side of the optocouplers are then connected to the Raspberryi GPIO pins. The optocouplers are needed because the KLR100 is using a 2x5 button matrix. A button matrix means that the buttons are connected in the following way to the microcontroller:
![](https://github.com/bachmmmar/velux_on_raspberry/blob/master/wiki/images/keypad_matrix.jpg?raw=true)

In my case I've used two Toshiba - TLP291-4 to connect the up button and the open/close button. The following circuitry was used:
![](https://github.com/bachmmmar/velux_on_raspberry/blob/master/wiki/images/optocoupler.png?raw=true)


I've used some magnet wire to connect the button traces on the backside of the PCB (see image).
![](https://github.com/bachmmmar/velux_on_raspberry/blob/master/wiki/images/pcb.jpg?raw=true)


##Software
The Software part consists of Raspberry Pi configuration and the script to togle the GPIOs in the right way.

The configuration does
* install the Apache Webserver
* install PHP
* configure GPIOs to be accesssed by userspace programm ([Access GPIO without root](https://dissectionbydavid.wordpress.com/2013/10/21/raspberry-pi-using-gpio-wiringpi-without-root-sudo-access/))