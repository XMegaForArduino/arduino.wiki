# Differences between Arduino IDE Versions (and associated code changes)

This project was originally developed for the Arduino 1.05 release, but has been updated to be consistent with the source repository used by 1.06.  Although it is likely to work with the earlier releases, future releases may have specific requirements, new APIs, and bug fixes, and as such may require the newest IDE.  These version-related changes will be described here for reference.

As additional IDE version-related updates are made, they will be documented here.

## Relevant changes in Arduino 1.06

### Core and Variants<br>
* boards.txt has minor differences.  The patch file 'patch.boards.txt' should work as-is
* pins_arduino.h changes 'LED_BUILTIN' from uint8_t constant to '#define'
* pins_arduino.h adds macro 'digitalPinToInterrupt(n)'
* pins_arduino.h adds macros for SERIAL_PORT_MONITOR, SERIAL_PORT_HARDWARE, etc.
* Arduino.h adds 'initVariant()' and 'atexit' (both are 'weak' functions)
* wiring_private.h has definitions for EXTERNAL_INT_0 (etc.) and EXTERNAL_NUM_INTERRUPTS (these are implemented in pins_arduino.h for the xmega)
* main.c adds call to weak function 'initVariant()' before optional USB init and call to 'setup()'
* enhancement to String class (WString.h, WString.cpp)
* enhancement to USBAPI.h, USBCore.cpp
* Print.h adds 'write' overload for char * (vs ONLY uint8_t *)
* Print.cpp minor edits, consistent with String enhancements
* GPL license change (and header/source banner mods), including MIT --> GPL on IPAddress.h
* partial re-write of CDC.cpp

(project modified to reflect 1.06 changes, verified compatible with 1.05 IDE)

## libraries<br>
* SD library, modifies File.cpp and SD.h by removing File::~File() trivial implementation



