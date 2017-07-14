Crowuino V1.1 is almost the same as Crowduino V1.0. It adds Wireless program funtion and improved a little that the RX and TX will be lighting when only plug 9v DC supply in the version 1.0. it will be lighting only when program the 328 now.
The Crowduino is Arduino compatible board. Based on arduino Duemilanuve Schematic, 100% compatible to its existing program, shield and IDEs.

It is a microcontroller board based on the ATmega328 (datasheet). It has 14 digital input/output pins (of which 6 can be used as PWM outputs), 6 analog inputs, a 16 MHz ceramic resonator, a USB connection, a power jack, an ICSP header, a reset button, and a XBee socket. It contains everything needed to support the microcontroller; simply connect it to a computer with a USB cable or power it with a AC-to-DC adapter or battery to get started.
Crowduino differs from all preceding boards in that it contains Shield and XBee socket . it adapts to all the shield that compatible with arduino Uno. it also adapts to the Xbee modules from Digi,and any module with the same footprint.

Features:

It contains Bee Shield that you can wireless communicate to the microcontroller

Flat DC Jack.

Inherits all of Arduino Duemilanuve's features.

Compatible to Uno's pin layout, screw hole and dimensions.

Evolved with SMD components.

Interface Function:

![2](https://www.elecrow.com/wiki/images/a/a3/Crowduino.png)

Usage

Except 100% compatible with Arduino,Crowduino has another funtion that it also adapts to the Xbee modules from Digi,and other Bee module with the same footprint.

Wireless program

Hardware needed:

1. Crowduino V1.1

2. Two XBee module.

3. USBSerial Adapter.
4. USB cable.

![3](https://www.elecrow.com/wiki/images/1/19/Hardware_needed.jpg)


Software needed:

1. Arduino IDE

2. X-CUT software


Configure the XBee Module

Step 1. Configure the transmitter
One XBee will act as the 'reset transmitter', it will be attached to the computer via USBSerial adapter and wireless send programming commands to the receiver. Lets set this one up first
Connect XBee modem to your computer using USBSrial Adapter.

Note: push the switch to 3V3.

![4](https://www.elecrow.com/wiki/images/thumb/4/42/Wireless_programing1.JPG/400px-Wireless_programing1.JPG)

And start to configure the X-CTU.

![5](https://www.elecrow.com/wiki/images/a/a2/Wireless_programing2.gif)

Once you've connected/tested that you can communicate with the modem, go to the configure tab and read in the current setup
Then set the following:
The PAN ID should be some 4 digit hex number that will only be used by these two modems - to prevent confusion

![6](https://www.elecrow.com/wiki/images/6/66/Wireless_programing3.gif)

Set the baud rate to 57600.

![7](https://www.elecrow.com/wiki/images/a/a8/Wireless_programing4.gif)

Next we'll set the Packetization Timeout. This is what determines how long to wait before sending the characters over. We're doing some 'bulk transfer' when sending 10K programs over, so you'll probably want this number high like 10

![8](https://www.elecrow.com/wiki/images/2/25/Wireless_programing5.gif)

Set pin D3 to be a digital input

![9](https://www.elecrow.com/wiki/images/9/9a/Wireless_programing6.gif)

And set the Digital IO change detect to FF. Technically you can set it to 0x08, which is the mask to listen for only D3 but this certainly works fine.

![10](https://www.elecrow.com/wiki/images/c/c3/Wireless_programing7.gif)

Then press the Write Button, the transmitter is set up to send the current status of pin D3 to any listening modems.

Note: If one of the steps is set to wrong.press the restore button, then set all of the steps again.

![11](https://www.elecrow.com/wiki/images/b/bd/Wireless_programing8.jpg)

Finally setup the USBSerail Adapter so that the RTS pin will reset the Arduino. For Mac/Linux it will already be done but if you're using Windows you'll need to make a slight change to the driver preferences. In the Device Manager, select the USB COM port

![12](https://www.elecrow.com/wiki/images/6/6d/Wireless_programing9.jpg)

Then right click and select Properties

![13](https://www.elecrow.com/wiki/images/5/5d/Wireless_programing10.jpg)

Click on the Port Settings tab, and click on Advanced...

![14](https://www.elecrow.com/wiki/images/a/a6/Wireless_programing11.jpg)

Make sure Set RTS On Close is selected. Click OK.

Step 2. Configure the receiver
Now we will set up the other XBee so that it will listen to changes on pin D3. Connect it to the FTDI cable and read in the current configuration just like the first one.
The PAN ID should match the transmitter's

![15](https://www.elecrow.com/wiki/images/0/02/Wireless_programing12.gif)

Set the baud rate to 57600 to match the transmitter, again

![16](https://www.elecrow.com/wiki/images/f/f8/Wireless_programing13.gif)

Next we'll set the Packetization Timeout. This is what determines how long to wait before sending the characters over. We're doing some 'bulk transfer' when sending 10K programs over, so you'll probably want this number high like 10

![17](https://www.elecrow.com/wiki/images/6/6c/Wireless_programing14.gif)

Set pin D3 to be a digital output, default LOW.

![18](https://www.elecrow.com/wiki/images/9/9f/Wireless_programing15.jpg)

Set the I/O Output to Disabled. This will prevent the receiver from displaying the status update in the serial line and instead just toggle the matching pin.

![19](https://www.elecrow.com/wiki/images/9/9e/Wireless_programing16.gif)

Finally, set I/O line passing input address to FFFF. If you set up unique addresses for the receiver and transmitter xbees, of course you should change this to match but FFFF will match all addresses.

![20](https://www.elecrow.com/wiki/images/f/fc/Wireless_programing17.gif)

Now write the changes to the receiver XBee.

![21](https://www.elecrow.com/wiki/images/d/d0/Wireless_programing18.gif)

Step 3. Hardware install
solder to connect JP1 at the bottom of Crowduino V1.1.

![22](https://www.elecrow.com/wiki/images/c/c1/ConnectJP1.JPG)

Plug the receiver XBee to Crowduino, Plug the transmitter XBee to USBSerial Adapter. Power the Crowduino via DC 9v power supply or USB, connect the USB serial Adapter to computer via USB.

![23](https://www.elecrow.com/wiki/images/1/1d/Finished_install.JPG)

Now you can reprogram the Crowduino and also watch the serial monitor from more than 100 feet away. Don't forget the serial monitor must be at the same baud rate as programming because the XBees can only talk at their configured baud rate.























