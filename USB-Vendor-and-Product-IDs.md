The Arduino environment allows the 'pins_arduino.h' file to specify vendor and product IDs for use with the USB hardware (when available).

Unfortunately, every product must have unique combination of these IDs, and getting your own vendor ID is expensive.

http://www.usb.org/developers/vendor/

Fortunately, [Open Moko](http://wiki.openmoko.org/wiki/USB_Product_IDs) offers use of their manufacturing ID as long as you register your 'FOSS' product with them.  You DO have to register though.

Some time ago, Adafruit created an FAQ on the Uno, with a large section regarding the UNO's USB interface.  It also discusses things like USB Vendor and Product IDs in case you experiment with the 8u2 chip that's on the Arduino, which provides the USB serial (much like some of the xmegas could).

https://learn.adafruit.com/arduino-tips-tricks-and-techniques/arduino-uno-faq

Their comments were basically:<br>
<br>
If you want to make your own Arduino-compatible board, you have a few choices:<br>
* Don't use an 8u2, go with an FTDI chip instead that comes with a VID<br>
* If you're planning to make more than one board for your personal use, you will have to purchase a VID from USB IF for a one time $2000 fee [NOTE:  this is now $5000]<br>
* If you're making a single board for your own experimentation, you can pick a VID/PID that doesn't interfere with any devices on your computer and substitute those in<br>
* You can purchase licenses for single VID/PID pairs from companies that develop USB devices (we dont have any specific links at the moment)

However, you can't use the Arduino VID when distributing your own Arduino-compatibles!<br>
<br>
**NOTE** this really HURTS when your ATXMega has a built-in USB port, such as the ATXMega128A1U.<br>
<br>
<br>
A presentation was done 2 years ago at the Open Hardware Summit.  Here is a
[PDF Slideshow](http://2012.oshwa.org/files/2012/07/USBID-v1.1-oct9.pdf)
summarizing the main points.<br>
<br>
There is also an interesting summary page at
[OSHWA.ORG](http://www.oshwa.org/2013/11/19/new-faq-on-usb-vendor-id-and-product-id/)<br>
<br>
<br>
One company (voti.nl) was selling VID/PID combinations.  This was stopped by the USB-IF back in 2008.  A quote from an [archived page](http://web.archive.org/web/20100330044118/http://www.voti.nl/docs/usb-pid.html) is as follows:<br>
> I (and some other online shops) used to sell PID blocks, to be used with the VID we (each) bought from usb.org. That organisation sent me some threatening letters, demanding me to stop this activity. I don't think they are within their right to do so, but I don't want to be involved a long lawsuit, so I stopped selling PID blocks. At this moment (2008) I don't know of any other shops that still sell ID blocks, so I assume they received the same letter and reacted the same.

<br>
<br>
<br>
<br>
In conclusion, for TESTING PURPOSES ONLY, some of the header files in this repository may contain vendor and
product IDs that correspond to an existing Arduino product.  Remember, it is for TESTING ONLY.  DO NOT SHIP ANY PRODUCTS WITH THESE IDS IN THEM!  The Arduino implementation more or less requires that these IDs be
'hard-coded' into 'pins_arduino.h'.  I don't know of any other way to ensure compliance than to simply ASK everyone NOT to use those IDs, short of requiring EVERYONE to manually edit the files in order to get them to work, so that you would HAVE to read the disclaimer and/or edit them to suit your own product.  So please don't force me to do things like that as it makes testing and compiling for experimental purposes a LOT more difficult, ok?
