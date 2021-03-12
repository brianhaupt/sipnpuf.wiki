**I would suggest reading fully through the instructions before beginning the assembly.**

**Note:** you can click on any of the images below to see a larger version.

**Soldering tips:**  Start out by making sure your soldering iron is hot and the tip is clean.  Use a small wet sponge or wet paper towel to clean the tip of your soldering iron.  Hold the soldering iron down onto the copper pad you want to solder to.  Then feed solder into the space between the soldering iron tip and the copper pad.  You should see the solder melt and flow across the copper pad.  If there is a pin sticking up through the hole (like when soldering the joystick to the breakout board) then you should also see the solder wick up the pin.  When soldering a wire to a pad, strip the wire about the width of the pad you are soldering to, then "tin" the wire.  This is done by melting a little bit of solder on the tip of your iron, holding it against the end of the wire and then melting a little more solder onto the wire.  You do not want a blob of solder on the end of the wire... if that happens just clean the tip of your soldering iron on a wet sponge or paper towel and then wire most of the solder off of the wire.  If the insulation melts too far back on the wire, just cut off some of the tinned wire.  To solder the tinned wire onto the tinned pad, just hold the wire on top of the pad and place the soldering iron tip down on top of the wire and wait for the wire to flow between the wire and the pad.

## Here are the main pieces that we need to wire together.  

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

[<img src="https://github.com/brianhaupt/sipnpuf/blob/main/images/assembly4a.jpg" width="500"/>](https://github.com/brianhaupt/sipnpuf/blob/main/images/assembly4a.jpg)

We are going to leave the ground wire (connected to the GND pad on the pressure sensor) unconnected for now.

## Adding the joystick
You may want to drop a bolt or two through the holes to hold the joystick in place during wiring.

First we are going to solder the ground lead (GND) from the pressure sensor to the joystick pad closest to the pressure sensor.  At the same time, solder a second piece of wire to that pad that will go to the GND pin on the Trinket board.  We are also going to solder the other end of that second wire over to the GND pad of the Trinket.  These are the black wires in the picture. 

Next we are going to solder a wire from the 3V pad on the Trinket to the joystick board on the furthest pad from the pressure sensor.  This is the red wire in the picture.

[<img src="https://github.com/brianhaupt/sipnpuf/blob/main/images/assembly5a.jpg" width="500"/>](https://github.com/brianhaupt/sipnpuf/blob/main/images/assembly5a.jpg)

The last two wires to connect are for the joystick x and y axis signal that will run into A/D pins on the trinket.  

Solder a wire from the Trinket board pin 3 to the second pad on the joystick.  This is the gray wire in the picture.
Solder a wire from the Trinket board pin 4 to the third pad on the joystick.  this is the orange wire in the picture.

[<img src="https://github.com/brianhaupt/sipnpuf/blob/main/images/assembly6.jpg" width="500"/>](https://github.com/brianhaupt/sipnpuf/blob/main/images/assembly6.jpg)

Now you can add the rest of the bolts to hold the joystick in place, tightening nuts on the other side.  You may want to hold off on mounting the Trinket board into place until you get the mounting plate into the box.

## Optional LED
The LED is used to give some user feedback during use of the Sip-N-Puf.  It blinks during sip and during puf actions, and also blinks a pattern when in different modes.  The Sip-N-Puf will work without the LED if you don't want the feedback.

If you would like to add the LED then we just have a little more work to do.  You will need a resistor to put in series with the LED to limit the current, and depending on the LED color that you choose you can use a range of resistance values.  With a normal red or green led you would want to use a resistor in the range of 60 - 120 Ohms.  I went with a 120 Ohm resistor just so it isn't as bright.  Other colors may do better with a resistor on the smaller end of that range as they may have higher voltage drops than red or green leds.  I used an LED holder where you put the leads of the LED through a rubber grommet before soldering to the LED.  I trimmed the longer lead of the LED (positive lead - Cathode) and soldered a resistor (with its leads also trimmed) to it.  I then soldered a wire to the other side of the resistor.  This is the side of the LED with the red wire in the picture.  I then trimmed the shorter wire on the LED (negative - Cathode) and soldered a wire onto it. 

[<img src="https://github.com/brianhaupt/sipnpuf/blob/main/images/led1.jpg" width="500"/>](https://github.com/brianhaupt/sipnpuf/blob/main/images/led1.jpg)

I then slid some shrink tubing over the wire and resistor and shrunk it down using a heat gun.  If you don't have shrink tubing you can also use electrical tape or even hot glue to cover the bare leads.  If you have heat shrink tubing but not a heat gun then you can use a match or the barrel of the soldering iron to shrink down the tubing... just be careful not to melt the solder on the inside or your solder joint will come apart.

[<img src="https://github.com/brianhaupt/sipnpuf/blob/main/images/led2.jpg" width="500"/>](https://github.com/brianhaupt/sipnpuf/blob/main/images/led2.jpg)

In order to make room for the led to be mounted where shown, you have to cut a small chunk out of the mounting plate.  Used a side cutter, small saw or knife, or even your soldering iron, cut or melt out the portion of the mounting plate as shown.

[<img src="https://github.com/brianhaupt/sipnpuf/blob/main/images/led4.jpg" height="500"/>](https://github.com/brianhaupt/sipnpuf/blob/main/images/led4.jpg)
[<img src="https://github.com/brianhaupt/sipnpuf/blob/main/images/led5a.jpg" height="500"/>](https://github.com/brianhaupt/sipnpuf/blob/main/images/led5a.jpg)

Now we just have to solder the LED into the rest of it.  Solder the positive lead from the LED to the pad on the joystick that is furthest from the pressure sensor.  This is the red wire connected to the LED.  Be careful to make sure both wires are soldered securely to the pad.

Last, solder the negative lead from the LED to the pad labeled 1 on the Trinket.  This is the brown wire in the picture.

[<img src="https://github.com/brianhaupt/sipnpuf/blob/main/images/led6.jpg" width="500"/>](https://github.com/brianhaupt/sipnpuf/blob/main/images/led6.jpg)

Congratulations!  You are all done with the soldering portion of the project.
