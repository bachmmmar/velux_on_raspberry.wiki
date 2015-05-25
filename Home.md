# Velux on Raspberry Pi

The goal of this project is to control Velux blindfolds or windows by a Raspberry Pi. For this purpose the project is divided into a hardware part and a software part. The difficulties about Velux is the proprietary RF-protocol which they are using for communication.

## Hardware
The hardware part modifies a Velux KLR100 remote control. This seems to be the cheapest way to access the windows, because the KLR100 is in scope of delivery.
The modification simply connects the buttons of the remote control to an optocopler. The oposite side of the optocopler are then connected to the Raspberryi GPIO pins.

I've used some magnet wire to connect the button traces on the backside of the PCB (see image).
![](https://github.com/bachmmmar/velux_on_raspberry/blob/master/wiki/images/pcb.jpg?raw=true)



