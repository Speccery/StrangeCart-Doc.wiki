# Getting started guide

## Inspect the board

After shipping make sure there are no crooked pins in the expansion headers and everything looks good before plugging in.

## Power delivery

The board can be powered by the TI-99/4A computer or by the USB connector. It's ok to be powered by both sources simultaneously, the board has diodes which support this. Note that if the board is inserted into the computer it will still get power through the USB cable even when power is turned off. This is fine.

## First start 

When the computer is turned on with the board inserted, the leftmost LED should start to flash, it stays on for one second and then off for one second. This means the board is getting power. Check that the computer reset button S1 works (the leftmost button). Also check that the board reset button S4 works (rightmost button, when pushed the rightmost LED should be lit, indicating the board is getting power). 

The computer should start normally after reset. If not, turn the computer off and make sure the board is properly seated. Sometimes it may need some wiggling to make good contact.

After the normal boot up screen, by pressing any button you should see this screen:
<img width="726" alt="Screenshot 2022-04-12 at 8 36 23" src="https://user-images.githubusercontent.com/18168418/162888585-e4f75ab9-8b52-464c-bbea-818e42762e22.png">

The first ROM image is a modified version of the Texas Instruments Mini Memory Cartridge. It contains some BASIC language extensions which are specific to the StrangeCart.

## BASIC extension
There are currently just a few new commands, accessible from TI BASIC.
* CALL CARTS - displays the list of currently loaded cartridge images
* CALL CARTS(x) - selects cartridge image x and restarts the console. 
* SAVE STRANGE.P - save the currently loaded TI BASIC program into the RAM memory of the StrangeCart. The filename (here P) is ignored.
* CALL RUN - starts the currently loaded TI BASIC program using StrangeCart BASIC
* CALL LIST - lists the BASIC program loaded currently into the RAM of the StrangeCart's BASIC interpreter.
* CALL VSYNC - briefly pauses a BASIC program to wait for the next screen refresh. Useful for slowing down existing programs.

## Switching cartridges with buttons
The two buttons S3 and S2 can be used to change cartridge images. Changing the cartridge image happens on the fly and normally requires resetting the console to be able to actually use the newly selected cartridge.

The default ROM image is cartridge image 0. You can return to it by powering the system up again, or by first resetting the board and then the computer.

## Current cartridge set
The current prototypes ship with the following cartridge images preloaded for testing.

Listing the cartridges

<img width="730" alt="Screenshot 2022-04-12 at 8 49 15" src="https://user-images.githubusercontent.com/18168418/162889705-a3bbb55c-5772-43dd-9c1e-99842e023e76.png">

The available cartridges

<img width="727" alt="Screenshot 2022-04-12 at 8 49 31" src="https://user-images.githubusercontent.com/18168418/162889780-8368c88e-f212-42d9-9f93-8dd63daf829c.png">

The list is currently longer than what fits on the screen, image 0 is the default TI BASIC extension.