The srxtool is designed to communicate with the srx-programmer, dump data from the flash ICs or program the flash ICs. It makes usage of the programmer a little bit simpler than using a terminal application like teraterm or realterm.

**WARNING:** it seems this doesn't work properly in virtualized environments like VMWare workstation. Please don't try to do this in a virtual machine.

# Installation

[Grab the binary](https://github.com/synthtools/opensrxcard/tags) from the release page for your operating system and place it into some working directory.

# Compilation

If you want to compile the software yourself, it is very easy. [Download the golang compiler](https://go.dev/dl/), clone the git repostitory and run "go build" in the src/srxtool directory.

# Usage

For Linux users: as the tool and the user access the serial port, you'll might have to make sure the user has access to the serial port. Usually, this is done by adding the user to the "dialout" group.

srxtool is a command line tool. That means, you'll need to have a command line open. On Windows, you can search for "cmd" and open the command line interface. Change to the directory where you want to use the srxtool in and where you have placed the executable.

![image](https://github.com/synthtools/opensrxcard/assets/161233431/a3ac6cf1-cbbc-4369-97dc-6b705a53128c)

Run "srxtool -help" to see the usage options and some examples how to use the tool.

![image](https://github.com/synthtools/opensrxcard/assets/161233431/6493c859-8c4e-463e-8523-ec4ea6a5c711)

Then, find the right serial port by running "srxtool -devices". This will list all serial devices with the pointer what to look for (VID/PID). From there, you should be able to correctly determine the right serial port.

![image](https://github.com/synthtools/opensrxcard/assets/161233431/da31e94b-8a59-468b-b7a7-9ccdb1c38099)

In this example, the VID and PID of COM8 match VID=2341 and PID=003e.

# Dumping an image

## Introduction

The first thing to know when dumping an image is that the srxtool + srx-programmer have (at the moment) absolutely no flow control or error correction. As a result, if the data transfer is somehow interrupted, the resulting dump file might not be the same data as stored on the card. Such interruptions can be caused by all kinds of things like the writing data to the harddisk of a different software running in parallel or similar. The experience is that virtualized environments like VMware workstation don't work reliably at all!

As a result, we need to know when our dump was successful. For that reason srxtool and srx-programmer firmware have the possibility to calculate a crc32 checksum over the data on the flash ICs without transferring the data over to the operating system. This is done entirely on the srx-programmer firmware and the Arduino Due, so the possibilities for interruptions is reasonably limited.

The second thing to know when dumping an image is how many flash ICs you want to be dumped. Dumping and Programming both have an option "firsticonly". This option needs to be used when there is only one flash IC on the card. This is clearly visible when you look at the card and IC2 is empty. Most cards have two flash ICs though and you won't need this option.

## CRC32 Checksumming

So let's begin. Before dumping, we should always run a crc32 checksum onboard on the srx-programmer so that we know when the dump was successful. Always push the reset button on the Arduino Due before starting a process on it. It makes sure it isn't stuck in some undefined state. We calculate the CRC32 using "srxtool -mode crc32 -serialport COM8" (for two ICs). After that, the CRC32 calculation process starts. The process is slow and will take some time.

![image](https://github.com/synthtools/opensrxcard/assets/161233431/430daee7-3ea7-496a-b742-86c6cbc48851)

When it is finished, it looks like this:

![image](https://github.com/synthtools/opensrxcard/assets/161233431/dd570202-2816-47b9-97dd-564ee462fea2)

Take a note of the calculated CRC32 checksum.

## Dumping the flash
Reset the Arduino Due first. You should do this before every command line call you perform. Then run „srxtool -mode dump -serialport COM4 -out filename.bin“ to start the dump process. In my systems it takes roughly 25 minutes per flash IC, i.e., the overall process for two flash ICs will take approximately 50 minutes, maybe a bit less.

![image](https://github.com/synthtools/opensrxcard/assets/161233431/2444f54d-4d31-48af-8d83-8f7e5cfec41d)

![image](https://github.com/synthtools/opensrxcard/assets/161233431/5b14c65d-0150-4c48-9ec7-5f80ecadf780)

The tool outputs the CRC32 checksum over the dumped file. As you can see, the CRC32 checksum of the file matches the calculated CRC32 checksum of the programmer. So the contents of the dumped bin file are likely to be exactly the same as on the card’s flash.

To verify that the dumped image works, it might be a good idea to program it to an opensrx card.

