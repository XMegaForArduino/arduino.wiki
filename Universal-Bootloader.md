# Universal Bootloader

The 'bootloaders/xmega' directory contains a 'universal' bootloader that can support either the 'arduino' or the 'wiring' flash protocol.  Plans are to extend this to also support USB for specific devices.

Using the universal bootloader is relatively straightforward.  As an example the bootloaders/xmega64d4 directory contains 3 files:<br>
&nbsp;&nbsp;Makefile - the device-specific make file<br>
&nbsp;&nbsp;flash.xmega.sh - a sample shell script to flash 'user' hex images (modify for your OS)<br>
&nbsp;&nbsp;README - a description of the basic build/flash process for the bootloader<br>

'Makefile' contains two definitions that define the CPU for the bootloader, and the CPU target for the compiler.  Typically they are defined as follows:

    USE_TARGET=xmega64d4
    CPU_TARGET=at$(USE_TARGET)

In this case it will build a bootloader for an 'xmega64d4'.  If, for example, you wanted to build a bootloader for an xmega32a4, you could change the definition for 'USE_TARGET' as follows:

    USE_TARGET=xmega32a4

So, by making a minor change to 'Makefile' you can build and flash a bootloader for a different processor.

The basic process to support new processors would be:

1. Copy the files from a similar CPU's directory into a new directory, with a name similar to the bootloader (such as 'xmega32a4').
2. Modify 'Makefile' and 'flash.xmega.sh' accordingly

Then you can use 'make' and 'make flashboot' to build the bootloader (and flash it with an AVRISPMkII).

Keep in mind that the xmega processors use a PDI interface, which has a similar 3x2 pin configuration as the ISP header for ATmega processors.  The protocol, however, is completely different.  The AVRISPMkII is a programmer that supports both ISP and PDI, and works well with avrdude [as long as you use the most recent firmware on the AVRISPMkII - ATMel Studio can upgrade it].

