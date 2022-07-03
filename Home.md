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

