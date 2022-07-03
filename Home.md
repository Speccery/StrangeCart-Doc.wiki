# Welcome to the StrangeCart Documentation wiki!

Use the sidebar on the right to check out the other pages of this wiki.

### The current firmware

The current recommended file is **firmware-2022-06-16.bin**

* Support for system GROM override, GRAM type behaviour in the StrangeCart modified MiniMemory cartridge. New CALL GRAM(X) command.
* Minor bug fixes.

Comments for **firmware-2022-05-18.bin**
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

