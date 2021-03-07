# Assembly Instructions
Note: you can click on any of the images below to see a larger version.

##Here are the main pieces that we need to wire together.  

### Thumb Joystick
[<img src="https://github.com/brianhaupt/sipnpuf/blob/main/images/joystick1.jpg" height="300"/>](https://github.com/brianhaupt/sipnpuf/blob/main/images/joystick1.jpg)

### Trinket Microcontroller Board
[<img src="https://github.com/brianhaupt/sipnpuf/blob/main/images/trinket.jpg" height="300"/>](https://github.com/brianhaupt/sipnpuf/blob/main/images/trinket.jpg)

### Pressure Sensor
[<img src="https://github.com/brianhaupt/sipnpuf/blob/main/images/pressure_sensor.jpg" height="300"/>](https://github.com/brianhaupt/sipnpuf/blob/main/images/pressure_sensor.jpg)

## Assemble joystick breakout board
First we are going to solder the joystick onto the breakout board.  Carefully push the joystick into the breakout board being careful to arrange the pins so they all go through the holes.  

[<img src="https://github.com/brianhaupt/sipnpuf/blob/main/images/joystick2.jpg" height="300"/>](https://github.com/brianhaupt/sipnpuf/blob/main/images/joystick2.jpg)
[<img src="https://github.com/brianhaupt/sipnpuf/blob/main/images/joystick3.jpg" height="300"/>](https://github.com/brianhaupt/sipnpuf/blob/main/images/joystick3.jpg)

Solder 1 or 2 of the corner supports down and then make sure the joystick is seated flush and all the way into the breakout board.  Then continue solder the remaining pins on the joystick.

[<img src="https://github.com/brianhaupt/sipnpuf/blob/main/images/joystick4.jpg" height="300"/>](https://github.com/brianhaupt/sipnpuf/blob/main/images/joystick4.jpg)
[<img src="https://github.com/brianhaupt/sipnpuf/blob/main/images/joystick5.jpg" height="300"/>](https://github.com/brianhaupt/sipnpuf/blob/main/images/joystick5.jpg)

## Check the fit
First we are going to make sure that all of the parts that will mount to the mounting plate fit.  Depending on how well your printer is tuned, you may have to adjust the size of holes or the slot that the pressure switch slides into.  You may have to clean out holes with a drill bit or open up the slot for the pressure sensor with a small file or sandpaper.

[<img src="https://github.com/brianhaupt/sipnpuf/blob/main/images/assembly1.jpg" height="300"/>](https://github.com/brianhaupt/sipnpuf/blob/main/images/assembly1.jpg)
[<img src="https://github.com/brianhaupt/sipnpuf/blob/main/images/assembly2.jpg" height="300"/>](https://github.com/brianhaupt/sipnpuf/blob/main/images/assembly2.jpg)


## Add leads to pressure sensor
Next we are going to add wires to the pressure sensor.  The breakout board on the pressure sensor has holes for soldering wires to which would normally stick through the board and get soldered on the back.  We are going to use a method more like surface mount soldering by first melting solder onto the tops of the pads to fill in the holes.  Then we will tin some wires by melting a little bit of solder onto the ends, and then we will solder the wire across the top of the hole in the board.  This keeps the back of the breakout board smooth so as we slide it into the mounting plate the solder joints will not interfere with the mounting plate.
[<img src="https://github.com/brianhaupt/sipnpuf/blob/main/images/prewire_pressure_sensor.jpg" height="300"/>](https://github.com/brianhaupt/sipnpuf/blob/main/images/prewire_pressure_sensor.jpg)

## Soldering in the Trinket board

Now we are going to slide the pressure sensor down into its mounting slot, and put the Trinket board into its location.  You may want to put a small bolt into one corner of the Trinket or even a small dab of hot glue to hold it in place during soldering.

Next we are going to solder the wire from the VIN pad of the pressure sensor onto the USB pad of the trinket.  This is the white wire in the pictures, but of course you can use any color wire you have.

[<img src="https://github.com/brianhaupt/sipnpuf/blob/main/images/assembly3.jpg" height="300"/>](https://github.com/brianhaupt/sipnpuf/blob/main/images/assembly3.jpg)

Next we are going to solder the communications wires and the reset wire from the pressure sensor to the Trinket.  

Solder the wire from the SCL pad of the pressure sensor to the pad labeled 2 on the Trinket.  This is the blue wire in the picture.
Solder the wire form the SDA pad of the pressure sensor to the pad labeled 0 on the Trinket.  This is the green wire in the picture.
Solder the wire from the RST pad of the pressure sensor to the pad labeled RST on the Trinket.  This is the yellow wire in the picture.

[<img src="https://github.com/brianhaupt/sipnpuf/blob/main/images/assembly4.jpg" width="500"/>](https://github.com/brianhaupt/sipnpuf/blob/main/images/assembly4.jpg)

We are going to leave the ground wire (connected to the GND pad on the pressure sensor) unconnected for now.

## Adding the joystick
You may want to drop a bolt or two through the holes to hold the joystick in place during wiring.

First we are going to solder the ground lead (GND) from the pressure sensor to the joystick pad closest to the pressure sensor.  At the same time, solder a second piece of wire to that pad that will go to the GND pin on the Trinket board.  We are also going to solder the other end of that second wire over to the GND pad of the Trinket.  These are the black wires in the picture. 

Next we are going to solder a wire from the 3V pad on the Trinket to the joystick board on the furthest pad from the pressure sensor.  This is the red wire in the picture.

[<img src="https://github.com/brianhaupt/sipnpuf/blob/main/images/assembly5.jpg" width="500"/>](https://github.com/brianhaupt/sipnpuf/blob/main/images/assembly5.jpg)



[<img src="https://github.com/brianhaupt/sipnpuf/blob/main/images/assembly6.jpg" height="300"/>](https://github.com/brianhaupt/sipnpuf/blob/main/images/assembly6.jpg)