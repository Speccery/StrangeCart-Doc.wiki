# Welcome to the StrangeCart Documentation wiki!

Use the sidebar on the right to check out the other pages of this wiki.

## The current firmware

### The current firmware file is **firmware-2024-12-31.bin**
* Major update. I have worked a lot on the Basic interpreter but there are also other updates.
* Renamed the StrangeCart RAM BASIC program storage to STRA from STRANGE. So if you want to save the currently loaded TI BASIC program into the working RAM of BASIC on the strangecart side, this can be done with **SAVE STRA.A** In this STRA is the device name and A the filename which is ignored as the StrangeCart Basic only holds one program at a time in memory. Note that there is still the permanent SCD1 drive.
* StrangeCart BASIC now has an interactive mode which can be entered from TI BASIC using **CALL BASIC**.
* There is a known issue with initalization the interactive mode BASIC environment. The issue can be avoided by loading any BASIC program into the memory of the StrangeCart:
  * While still in TI BASIC, write a simple program such as:
  * **10 REM HELLO**
  * Save the program into the Basic working area:
  * **SAVE STRA.A**
  * Enter interactive mode:
  * **CALL BASIC**
  * Save the program as a template to the SCD1 drive (note that the SCD1 drive is case sensitive for filenames):
  * **SAVE "a.sc"** 
  * Note in the above that the StrangeCart interactive mode can only access the SCD1 drive currently and it is implied. Filenames need to be in quotes to avoid the filename becoming tokenized and corrupted that way.
* For more information look at the new documentation page 8.


### Comments for **firmware-2023-04-09.bin**
* Significant internal refactoring, moving more code to C++.
* Basic **INPUT** command has been implemented much more comprehensively with a new line editor. The line editor is going to be used for other things in the future. Currently it is still somewhat limited. It supports command history, navigating up/down will bring old entries back. The line editor runs on the ARM. Some limitations: the code does not properly handle multiline (long) input yet, and the input string length is currently limited to 40 characters. I will work on removing these limitations. Unlike before, input prompts and multiple variable input are handled "properly". Need more testing.
* When starting a Basic program with **CALL RUN** the color table is properly initialised the same way as with TI-Basic. This fixes color errors with some Basic games and other programs.
* FCTN+4 is used in normal TI-Basic to stop a running program. Now this standard way to stop a program is also supported by the StrangeCart Basic. Note that there is a caveat: the keys are only checked when the Basic program is checking the keyboard with INPUT or CALL KEY. This is is since checking the keys takes an eternity (requires the ARM code to ask the TMS9900 to do a keyboard scan - like every transition from ARM to TMS9900 takes a long time from the ARM's point of view). Thus the stop condition is only checked when the keyboard is scanned anyway.
* The **CALL DIR** output is slightly improved and a little less verbose. "Call dir" is used to list the contents of the SCD1 drive. For each file the name, flags (2 hex digits) and size are shown.
* Not really visible to the user, but the new firmware has new manufacturing testing features which make it easier for me to test that the boards work properly.
* This version has not been tested much yet!


### Comments for **firmware-2022-08-13.bin**
* Support for "streaming cartridge mode" to support very large cartridges with sequential access patterns.
* In order to use test this, I also uploaded to the repository an image containing the Bad Apple demo for the external flash chip, look for the file **flash_image-bad-apple.bin**
* Note that if you want to test this new capability, in order to update the external flash chip issue the following commands from the StrangeCart's command port (access via USB serial port, see further details on [this page in this wiki](https://github.com/Speccery/StrangeCart-Doc/wiki/3.-Uploading-a-cartridge-image-file,-USB-serial-port-access) ).
  * flash_erase 0 100000
  * check
  * xdl
  * The first command erases the first megabyte of the external flash. Do not erase the entire chip, or you will loose any content saved into the SCD1 drive. The second command does an empty check. The first 5 megabytes should be empty. The final command **xdl** puts the StrangeCart into a mode where you can send a new flash image with XMODEM.
* This firmware has not been tested otherwise, but also the Basic interpreter contains some bug fixes.

### The comments for **firmware-2022-06-16.bin**
* Support for system GROM override, GRAM type behaviour in the StrangeCart modified MiniMemory cartridge. New CALL GRAM(X) command.
* Minor bug fixes.

### Comments for **firmware-2022-05-18.bin**
* Runs at 150MHz
* TI Basic extension, i.e. go to TI Basic with menu option 1 and type commands there
  * Adds ability to list files stored in onboard storage, only works for SCD1: CALL DIR
  * Adds ability to delete files in onboard storage: DELETE "SCD1.FILENAME"
  * Fixed a bug with StrangeCart Basic handling of the FOR statement, now skips the loop if initial value beyond limit.

There are several different firmware versions available [here](https://github.com/Speccery/StrangeCart-Doc/tree/main/firmware). 

## About cartridge images
I realised that I probably have not really commented anywhere a key aspect of the different cartridge images supported and used by the StrangeCart. There are two main types:
- **Regular TI-99/4A cartridge images.**
  - With these the StrangeCart is just providing emulation of GROM and paged ROM. Thus you can run normal Extended Basic, games and so on.
  - Regular MiniMemory, i.e. supporting a cartridge with ROM, RAM and GROM.
  - These cartridge images are primarily stored in the serial flash chip, i.e. outside of the microcontroller.
- **StrangeCart specific cartridge images.**
  - The most important of these is the modified Mini Memory cartridge image, which integrates TI Basic with StrangeCart microcontroller code.
  - A couple simple demos, which combine also StrangeCart ARM code with TMS9900 code.
  - These specific images are builtin to the firmware of the microcontroller. Thus even if the external flash chip is erased, these cartridges are available. Also, when the firmware of the microcontroller is updated, also these cartridges are updated.
  - In short these specific images use both ARM code and TMS9900 code and thus must be in sync.

Just to highlight one point: the "standard" StrangeCart ROM images include two versions of the MiniMemory cartridge:
- The good old TI cartridge, with 4K ROM, 4K RAM and 6k of GROM. No extra functionality.
- The modified image for the StrangeCart, with 4K ROM, 4K RAM, 8K of GROM. Interfaces with ARM side code. Enables running of TI BASIC with the StrangeCart's microcontroller.

### TODO list for material to be added ###
- SSD1306 type screen support
- On-board TI Basic documentation
- **DONE** Explain diagnostic mode
- **DONE** Explain SCD1 drive
- **DONE** Updating firmware

## Buttons and LEDs

![StrangeCart Board Overview 002](https://user-images.githubusercontent.com/18168418/162886886-20c195b3-7410-4d08-b3ad-257e6ac16755.jpeg)


## Connectors

![StrangeCart Board Overview 003](https://user-images.githubusercontent.com/18168418/162886893-6c115b91-2ce7-42c5-8547-f5e1d94aafd8.jpeg)

