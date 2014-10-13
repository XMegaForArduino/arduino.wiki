# Built-in Board Support in the 'variants' sub-directory

The following board variants are currently supported 'out of the box' by this project:

### atxmega64d4

This is a generic implementation of the ATXMega64d4 processor, and the first one supported by the project.  It maps Port D's serial (pins 2,3) to digital 0,1 and Port C's SPI (5-7) to pins 11-13, for Arduino compatibility.  Port C's TWI is mapped to digital pins 20,21.  Port R pin 1 is mapped to the 'DEFAULT_LED'.
<br>
<br>
### atxmega32e5

This is a generic implementation of the ATXMega32e5 processor.  It maps Port D's serial (pins 2,3) to digital 0,1 and Port C's SPI (5-7) to pins 11-13.  Port C's TWI is mapped to digital pins 16,17.  Port R pin 1 is mapped to the 'DEFAULT_LED'.
<br>
<br>
### atxmega128a1

This is a generic implementation of the ATXMega128A1 processor.  Work in progress.


<br>
<br>
### cc0_atxmega_e5

This is a specific board implementation for the [cc0 atxmega32e5 breakout board](https://www.tindie.com/products/andete/atxmega32e5-breakout-board/), which (as it says on the tin) breaks out the atxmega32e5 pins as 2 rows of breadboard-compatible pins.  It also correctly handles the re-mapping of Port D (6,7) to the default serial port, which is broken out as an 'FTDI friend' compatible header.

this is a work in progress


<br>
