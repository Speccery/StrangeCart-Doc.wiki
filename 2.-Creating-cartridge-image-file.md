## Cartridge image file

The StrangeCart stores cartridge images in its onboard flash memory. The cartridge images are stored as part of the firmware and as an image file, which is stored into another memory chip.

The firmware can only contain a few cartridge images due to flash memory size limitations. These cannot currently be set by the user but rather come baked in. They are pieces of software which closely interact with the StrangeCart functions and cannot be run without it.

The image file is where most of the cartridges would be. This file can be created by the user and uploaded into the StrangeCart. The contents of the file are typically ROM and GROM images, configured as cartridges.

## Contents of the image file
The image file contains cartridges. A cartridge is a collection of assets, which when combined form the cartridge. With the right contents, the StrangeCart cartridges can emulate almost all existing TI-99/4A cartridges. 

A cartridge may contain:
* ROM image file, up to 8K bytes
* a banked ROM image file, may contain up to 128K of ROM material
* GROM image file, up to 40K
* System GROM override file, which enables overriding the built-in 18K GROM of the computer.
* Other stuff

## flash_creator

flash_creator is a command line tool written in C++. It can be used to create cartridge files and the overall image file. The tool has been developed on macOS, but since it should use just POSIX APIs it can be simply compiled for Linux as well, and should be a simple matter to compile it for Windows.

Each invocation of flash_creator builds one cartridge image.

Running flash_creator from command line displays the usage:
```
./flash_creator
flash_creator: create a simple flash binary image
        -name <name>     Output cartridge or file name
        -out <filename>  Give a name to the output file
        -grom <filename> Input GROM filename
        -rom <filename>  Input ROM image
        -file <filename> Make a file, not a ROM image, from contents of the file.
        -minimem         Make a minimem style cartridge, 4K ROM 4K RAM
        -sysgrom <filename> Override system GROM
        -arm <filename>  Input ARM binary
        -gshrink         Shrink last GROM to 6K.
        -append          Append to output file.
        Example:
        ./flash_creator -name "TI Invaders" -out invaders.bin -rom roms/TI-InvaC.Bin -grom roms/TI-InvaG.Bin -gshrink
```

## How to create a cartridge image file?

You simply use flash_creator repeatedly, to build the image file and then append additional cartridges to it, for example:
```
#!/bin/bash
# EP 2021-04-30
# Create the rom images into a merged file.

./flash_creator -name "TI Invaders"         -out flash_image.bin -rom roms/TI-InvaC.Bin -grom roms/TI-InvaG.Bin -gshrink
./flash_creator -name "Parsec"      -append -out flash_image.bin -rom roms/PARSECC.BIN  -grom roms/PARSECG.BIN
./flash_creator -name "Car Wars"    -append -out flash_image.bin -grom roms/CarWarsG.Bin -gshrink
./flash_creator -name "Defender"    -append -out flash_image.bin -rom roms/Defender.C.bin
./flash_creator -name "Mini Memory" -append -out flash_image.bin -grom roms/MiniMemG.Bin -rom roms/MiniMemC.Bin -gshrink -minimem
cat roms/TIExtC.Bin roms/TIExtD.Bin > roms/TIExtC16K.Bin
./flash_creator -name "TI Extended Basic" -append -out flash_image.bin -grom roms/TIExtG.Bin -rom roms/TIExtC16K.Bin
./flash_creator -name "Raycaster"   -append -out flash_image.bin -rom roms/raycaster8.bin
./flash_creator -name "Zaxxon"      -append -out flash_image.bin -rom roms/zaxxon8.bin
./flash_creator -name "Modifed system GROM" -append -out flash_image.bin -sysgrom roms/sysgrom.bin
cat roms/RXBC.Bin roms/RXBD.Bin > roms/RXB16K.Bin
./flash_creator -name "Rich Extended Basic" -append -out flash_image.bin -rom roms/RXB16K.Bin -grom roms/RXBG.Bin
cat roms/RXB2020C.Bin roms/RXB2020D.Bin > roms/RXB2020-16K.Bin
./flash_creator -name "RXB2020D"    -append -out flash_image.bin -rom roms/RXB2020-16K.Bin -grom roms/RXB2020G.Bin
./flash_creator -name "Munch Man"   -append -out flash_image.bin -rom roms/MunchMnC.Bin -grom roms/MunchMnG.Bin -gshrink
./flash_creator -name "Alpiner"     -append -out flash_image.bin -rom roms/ALPINERC.Bin -grom roms/ALPINERG.Bin -gshrink
./flash_creator -name "Extended Parsec" -append -out flash_image.bin -rom roms/ExtParsec.bin
./flash_creator -name "AMS mem test4" -append -out flash_image.bin -rom roms/AMSTEST4-8.BIN
```
The above builds the image file, called **flash_image.bin**. 

Note that if a cartridge ROM consist of several files, like above for example the TI Extended Basic cartridge ROM files are TIExtC.Bin and TIExtD.Bin, those need to be combined into a single file, since flash_creator only accepts one file of each type to be included in the final cartridge image.

