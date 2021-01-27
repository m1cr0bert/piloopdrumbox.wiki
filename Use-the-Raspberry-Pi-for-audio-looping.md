## 27 January 2020
Here is the final render of the box:  
![render3](https://github.com/roberthofman/piloopdrumbox/blob/main/images/render3.jpeg)

## 24 January 2020
Here we go, printing has started!  
![print](https://github.com/roberthofman/piloopdrumbox/blob/main/images/3d_print.gif)

## 16 January 2020
The coding part is pretty much done! Will be covered in a video soon :)
We fixed the wiring up of the buttons and the LCD, and Peter made a new render of the final components:  
![render](https://github.com/roberthofman/piloopdrumbox/blob/main/images/render.jpeg)
![knopjes](https://github.com/roberthofman/piloopdrumbox/blob/main/images/knopjes.jpeg)

## 1 January 2020
I spend some time during the Christmas break on the code. I did stick to PureData, which turns out to be very effective for timing/recording/looping etc. I plan to cover the code in a short video in the coming weeks. In order to work with the GPIO buttons, I will need to use Python. So to communicate between Python and PD, I use a socket (TCP) connection. 

Sending data to PD turns out to be very easy. An echo command with 'pdsend' will do the trick:
`os.system("echo '" + CHANNEL + " " + MESSAGE + ";' | "pdsend " + PORT)`
Within PD I route the messages using the channel number to the appropriate variables. 

The buttons will probably be delivered next week, so then the soldering starts. Very curious how it will end up!

## 13 December 2019
As of now, I plan to combine Python with PureData (as the guy from this [video](https://www.youtube.com/watch?v=_nBK8sAl9nw&t=854s) shared all of his code, I think that would be a good start). PureData is a visual code language which is often used for building musical instruments/pedals/effects/etc, so that seems appropriate. 

Together with Peter (luckily with a lot more technical knowledge than I have), we made a list of items we would definitely need:
1. [Buttons](https://www.sparkfun.com/products/7835) and a [PCB](https://www.sparkfun.com/products/8033) to wire up the buttons. As the Pi has a limited amount of GPIO pins, it is not very efficient to wire up 16 different buttons. Luckily this PCB has a matrix schema for the buttons, such that only 8 pins can be used (4 rows, 4 columns). 
2. A [soundcard](https://www.thomann.de/nl/behringer_ucontrol_uca_222.htm), which works well with the Pi and PureData (according to their website at least). 
3. LED's, RGB for some whiny colors on the buttons. These can be wired up using the same PCB as the buttons. 
4. An [LCD](https://opencircuit.nl/Product/16x2-Karakters-lcd-module-blauw-5V), mainly to visualize the beat/tempo of the loop, and for settings. To reduce the number of pins, and for an easy connection with the Pi, I also used an [I2C interface](https://opencircuit.nl/Product/I2C-LCD-interface-module). 
5. Jumper cables, to wire up the PCB to the Pi
6. Diodes, for the buttons
I got the technical stuff for 3,4,5 and 6 from [opencircuit](https://opencircuit.nl/), which were super fast in delivering the first parts. Now we wait for the soundcard and the buttons to arrive and we can start to wire it all up. Finally, I would like to share the initial render for the box, also made by Peter (friends TU Delft ftw)! 
![First delivery](https://github.com/roberthofman/piloopdrumbox/blob/main/images/first_delivery.jpeg)
![First render](https://github.com/roberthofman/piloopdrumbox/blob/main/images/init_render.jpg)



# Usefull sources for reference
* puredata: https://puredata.info/docs/raspberry-pi/
* Linux audio/rpi: https://wiki.linuxaudio.org/wiki/raspberrypi
  * e.g.: The RPi has a USB2.0 controller that apparently can cause issues with USB1.1 audio interfaces. The solution is to force the controller to use USB1.1 mode. You can do this by adding the following kernel parameter to your /boot/cmdline.txt file on your RPi: 
`dwc_otg.speed=1`