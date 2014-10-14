# Differences between Arduino Versions

This project was originally developed for the Arduino 1.05 release.  Although it is likely to work with earlier releases, future releases may have specific requirements.  These will be described here.

## Arduino 1.06

* boards.txt has minor differences.  The patch file 'patch.boards.txt' should work as-is
* pins_arduino.h changes 'LED_BUILTIN' from uint8_t constant to '#define'
* pins_arduino.h adds macro 'digitalPinToInterrupt(n)'
* pins_arduino.h adds macros for SERIAL_PORT_MONITOR, SERIAL_PORT_HARDWARE, etc.
* Arduino.h adds 'initVariant()' and 'atexit' (latter is a 'weak' function)
