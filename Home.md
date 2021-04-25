# Welcome to the Low Cost Sip-N-Puf wiki!

What is it?
A Sip-N-Puff device is used by people who have limited mobility and need to use their mouth to control electronics.  Some Sip-N-Puff devices only act as switches, while others emulate a mouse, joystick, or even keyboard.  This project is (initially anyway) going to focus on a low cost implementation focused on emulating a mouse for a PC or mobile device.

There are a few other projects on the internet as open source projects but they are either more expensive, harder to assemble, or have main parts that are harder to source.  Most of the other projects also require access to 3D printed parts so I didn't see that as a hurdle, but I wanted to have a design that was easier to clean so I went with an injection molded enclosure.  I wanted to make it easy to assemble.  Although some soldering is required, none of it is critical to alignment or assembly, and all gets hidden inside the box.

## Operating Instructions
1. Mount the Sip-N-Puf so it is easily reachable by the user.
2. Plug the device into a PC, tablet, or phone that the device is to be used with.
3. Sipping and Puffing actions emulate left and right click actions.
4. Move the joystick with your lips, tongue, mouth, or cheek to move the mouse cursor on the screen.  The further you move the joystick from the center, the faster the mouse moves.
5. Holding a Puf action switches the device between mouse cursor movement mode and scrolling mode.  When in scrolling mode, moving the joystick up and down acts like the wheel on the mouse.  Moving the joystick side-to-side is ignored in scrolling mode.

### Customizations
Several customizations are possible just by editing a simple text file that is stored right on the Sip-N-Puf device.  This includes 
* Swapping horizontal and vertical axis, inverting the horizontal axis, and inverting the vertical axis; which allows you to orient the device in any orientation that is needed.
* Defining the maximum reach in each direction (up, down, left, and right) individually so that any limitations in movement can be accommodated.  Values are normalized to -1.0 to 1.0 so setting values outside of this range may have undesired results.
* Defining a dead-band in each direction to help avoid unwanted movements around the center of the joystick (no mouse movement).  Values should remain inside the ranges that were set for the maximum reach.
* Adding an exponential factor (squared input) to the joystick movement.  This will help move the mouse more accurately at slower speeds, while not giving up faster speeds at the joystick is pushed out toward its maximum reach.
* Changing the maximum mouse speed (This has a similar effect as the mouse setting in your operating system, but is independent).
* Adjustable delay before switching modes between mouse and scrolling modes.
* Adjustable scroll speed and delay between scroll actions.  Changing the sign of the scroll speed will reverse the direction of scrolling.  This allows you to reverse the action taken by the mouse wheel.
* Independent adjustable thresholds for the strength of the Sip and Puf actions.
* Swapping the Sip and Puf actions (swapping left and right click).

Open settings.py file on the SIPNPUF drive in a text editor such as "Notepad".  Adjust values after the equal sign ('=') for each setting.  Values of "True" and "False" are acceptable for any of the boolean values, while numbers including a floating point and an optional negative sign are acceptable for many of the other settings.  After the file is saved (or the editor is closed after saving),  the device will reset and start using the new settings. 

## Project Goals
* Low cost
* Easy to build
* Uses easily attainable parts that are available as normal stock from suppliers
* Safe and easy to use - no special drivers
* USB Powered

## Bill of materials
All prices are listed as of the time of this page being published.  Prices are not under my control and are subject to change per the seller.
### Main components
* [Adafruit Trinket M0](https://www.adafruit.com/product/3500) ($8.95)
* [Adafruit MPRLS Ported Pressure Sensor Breakout - 0 to 25PSI](https://www.adafruit.com/product/3965) ($14.95)
* [Adafruit Analog 2-aix Thumb Joystick with Select Button + Breakout Board](https://www.adafruit.com/product/512) ($5.95)
* [Polycase LP-21P Plastic Enclosure](https://www.polycase.com/lp-21p?gclid=Cj0KCQjwgo_5BRDuARIsADDEntT8Jz5PNGhTeOHcH6SAysJllJPIjIdTgPJOtlHFCvwej3dTSgC9rG4aAoSiEALw_wcB) ($3.39) This includes screws to attach the cover
* [Polycase PCB Mounting Screws](https://www.polycase.com/screws-mbr-100) ($3.96 for 100 screws)
* [Luer Fitting](https://www.nordsonmedical.com/Shop/Fluid-Management/Products/MTLL220-1) ($0.17 - but min qty is 100 at $17.36) MTLL220-1 Male Luer Integral Lock Ring to 200 Series Barb, 3/32" (2.4 mm) ID Tubing, White Nylon. 
  
  Free Samples are available but I don't know what the conditions are to receive them. CAD Models are also available in several formats if you have the means to 3D print one yourself
* Silicon Tubing [Amazon.com Link](https://www.amazon.com/gp/product/B01F4BJ7PI/ref=ppx_yo_dt_b_asin_title_o07_s00?ie=UTF8&psc=1) - need about 4.5" (12cm) ($11.34 for 16') 2.5 mm x 5 mm Silicone Translucent Tube Water Air Pump Hose Pipe, 16' Long, 0.1 inches ID  or similar
* Syringe Filter ($1.00 - pack of 10 for $9.99 - this is a consumable item that should be changed periodically) [Amazon.com Link](https://www.amazon.com/gp/product/B07D74JRMZ/ref=ppx_yo_dt_b_asin_title_o07_s01?ie=UTF8&psc=1) or similar
* Dental Disposable Saliva Ejectors ($0.08 - Pack of 100 for $8.00 - this is a consumable item that should be changed periodically) [Amazon Link](https://www.amazon.com/gp/product/B06XPNBW4C/ref=ppx_yo_dt_b_asin_title_o06_s00?ie=UTF8&psc=1) Or similar
### Misc electronics parts 
* qty 1 - 5mm LED of your favorite color
* qty 1 - 60-150 Ohm Resistor
* 24-28 AWG Wire
* qty 4 - 2-56 Nylon machine bolts or hot glue gun and glue
* qty 4 - M3-0.5 x 12mm Machine Bolt ($7.88 for qty 100) [Amazon Link](https://www.amazon.com/gp/product/B07CK58Z48/ref=ppx_yo_dt_b_asin_title_o08_s01?ie=UTF8&psc=1)
* qty 4 - M3-0.5 Self-Lock Nylon Hex Nuts ($6.99 for qty 100) [Amazon Link](https://www.amazon.com/gp/product/B075ZZW7VL/ref=ppx_yo_dt_b_asin_title_o08_s00?ie=UTF8&psc=1)
* Solder

## 3D printed parts
Since one of the goals of this project was to make it easy to assemble, I figured the best way to do that would be to make a custom mounting plate to hold the main components into place.  With 3D printers being so common these days, I figured I would design a single part to hold all of the other parts into place inside the box.

I printed all of these parts using standard settings with a 0.2mm layer height, 1.2mm top, bottom and walls, with 20% infill.  None of these parameters are that critical as long as you end up with a fairly solid feeling print.

Here is the .stl files:
* [Mounting Plate](https://github.com/brianhaupt/sipnpuf/blob/main/cad/SNPMntPlt4.stl) (Print with flat face against build plate)
* [Filter Holder](https://github.com/brianhaupt/sipnpuf/blob/main/cad/FilterHolderRev1.stl) (Print with larger diameter against build plate)
* [Joystick washer](https://github.com/brianhaupt/sipnpuf/blob/main/cad/SNPJSWasher.stl) (Print flat)

Make sure you orient the parts in the way that makes most sense on your printer.

## Tools Required
* 3D printer and filament
* Drill and bits or Dremel with appropriate accessories 
* Small file or sand paper
* Soldering iron
* Wire cutter/stripper
* Screw driver, hex key, small adjustable wrench
* Knife
* Hot glue gun and glue

## Assembly Instructions
* [Housing Modifications](https://github.com/brianhaupt/sipnpuf/wiki/Housing-Modifications)  Instructions on how to modify the main housing or where to find the files to 3D print your own.
* [Wiring Instructions](https://github.com/brianhaupt/sipnpuf/wiki/Wiring-Instructions)  Step-by-step wiring instructions to help you through the soldering portion of the project.

## Software Support and Code
* [Software Updates and Installation](https://github.com/brianhaupt/sipnpuf/wiki/Software-Updates-and-Installation) Instructions to get it up and running fast
* Software structure More information about the application code in case you want to modify it, or just learn more about it.