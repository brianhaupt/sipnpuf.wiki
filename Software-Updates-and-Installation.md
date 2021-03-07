# Software Updates and Installation

**NOTE:** All of the files you need to get the Trinket ready can be found on this GitHub space.  If you want to run later versions of any of the software provided by Adafruit, you can find it in the links listed at the bottom of this page.

The main computing device in this design is the Adafruit Trinket M0 microcontroller board.  It is programmed using CircuitPython so you don't need any installs, IDEs or compilers on your machine.  You can use any computer, even ChromeBooks or computers you can't install software on to setup your Sip-N-Puf.  You can even modify the code with the exact same setup.  

This project takes advantage of the Trinket's build in USB support, along with the native I2C and built in analog to digital converter (A/D).  The USB is used to emulate an HID device for computers and mobile devices that can use a USB mouse.  The I2C peripheral is used to talk to the pressure sensor that detects the sipping and puffing action of the user that is then turned into mouse clicks and commands to change modes.  The A/D converter is used to sense the joystick and turn that into mouse movements including direction and speed.  All of this is built into a small, low-cost controller that is perfect for an application like the Sip-N-Puf.

If you want to know more about this controller, or how to develop with it, click here: [Adafruit Trinket M0 Overview](https://learn.adafruit.com/adafruit-trinket-m0-circuitpython-arduino/overview)

To get ready to run the Sip-N-Puf application you need to install a newer version of the bootloader and CircuitPython into the board.  Don't worry.... it's simple!

Download the **UPDATE LINK HERE** bootloader and **UPDATE LINK HERE** CircuitPython used by the Sip-N-Puf application. (As of this page publishing, UF2 Bootloader Ver 3.10.0 and CircuitPython Ver 5.3.1)

Plug the Trinket board into your computer, then push the reset button on the Trinket board twice.  This should put the board into a bootloader mode and you will see a drive appear on your machine.  You should see a file on the drive called INFO_UF2.TXT that indicates which bootloader is currently installed on the board.  To update the bootloader, just copy the UF2 bootloader that you downloaded onto the drive.  This will cause the Trinket to reboot.  The drive will momentarily disappear and then come back.  Next copy the CircuitPython installer onto the drive.  This will take a few seconds to install and then reboot again.  This time the drive should contain a folder called "lib" along with a boot_out.txt file that indicates the version of CircuitPython that is now running.

Next you need to copy the library files used by the Sip-N-Puf application onto the Trinket board.  
Copy the files from **UPDATE LINK HERE** into the lib folder on the Trinket drive.

Copy the application files code.py and settings.py onto the root of the Trinket drive.  This will cause the Trinket to reboot and start running your application.

Congratulations, your Sip-N-Puf should now be working as a mouse on your computer.


[Full instructions can be found here on the Adafruit website for the Trinket M0 development board.](https://learn.adafruit.com/adafruit-trinket-m0-circuitpython-arduino/circuitpython)

If you want to download the latest versions of the UF2 Bootloader and CircuitPython, [click here.](https://circuitpython.org/board/trinket_m0/)