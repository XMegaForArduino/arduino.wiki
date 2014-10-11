# Using the 'pins_arduino.h' for a custom board

One of the most flexible things the Arduino IDE allows you to do is set up a custom board via the 'variants' directory tree and 'pins_arduino.h'.

TODO:  general description of how it works


## Customized Serial Ports

There are '#define's you can use to customize the serial port definitions.  For some CPUs there may be as many as 8 USARTs.  You can map the pins however you like in the various mapping arrays, but making sure they are assigned correctly takes a bit of work.

The default values are as follows:<br>
<br>
&nbsp;// serial port 0<br>
&nbsp;#define SERIAL_0_PORT_NAME PORTD<br>
&nbsp;#define SERIAL_0_USART_NAME USARTD0<br>
&nbsp;#define SERIAL_0_USART_DATA USARTD0_DATA<br>
&nbsp;#define SERIAL_0_RXC_ISR ISR(USARTD0_RXC_vect)<br>
&nbsp;#define SERIAL_0_DRE_ISR ISR(USARTD0_DRE_vect)<br>
&nbsp;//#define SERIAL_0_REMAP PORTD_REMAP /* define THIS to re-map the pins from 0-3 to 4-7 on serial port 0 */<br>
&nbsp;#define SERIAL_0_REMAP_BIT 4    /* the bit needed to remap the port if SERIAL_0_REMAP is defined */<br>
&nbsp;#define SERIAL_0_RX_PIN_INDEX 2 /* the pin number on the port, not the mapped digital pin number */<br>
&nbsp;#define SERIAL_0_TX_PIN_INDEX 3 /* the pin number on the port, not the mapped digital pin number */<br>
<br>
&nbsp;// serial port 1<br>
&nbsp;#define SERIAL_1_PORT_NAME PORTC<br>
&nbsp;#define SERIAL_1_USART_NAME USARTC0<br>
&nbsp;#define SERIAL_1_USART_DATA USARTC0_DATA<br>
&nbsp;#define SERIAL_1_RXC_ISR ISR(USARTC0_RXC_vect)<br>
&nbsp;#define SERIAL_1_DRE_ISR ISR(USARTC0_DRE_vect)<br>
&nbsp;//#define SERIAL_1_REMAP PORTC_REMAP /* define THIS to re-map the pins from 0-3 to 4-7 on serial port 1 */<br>
&nbsp;#define SERIAL_1_REMAP_BIT 4    /* the bit needed to remap the port if SERIAL_1_REMAP is defined */<br>
&nbsp;#define SERIAL_1_RX_PIN_INDEX 2 /* the pin number on the port, not the mapped digital pin number */<br>
&nbsp;#define SERIAL_1_TX_PIN_INDEX 3 /* the pin number on the port, not the mapped digital pin number */<br>
<br>

You will notice there are 2 commented out entries for 'SERIAL_0_REMAP' and 'SERIAL_1_REMAP'.  If you comment out these definitions, the remap register will put the USART on pins 6/7 of the port instead of pins 2/3.  So in the case of a board where you wanted PORTD pins 6/7 for the default Serial port, your definitions would look like this:<br>
<br>
&nbsp;#define SERIAL_0_PORT_NAME PORTD<br>
&nbsp;#define SERIAL_0_USART_NAME USARTD0<br>
&nbsp;#define SERIAL_0_USART_DATA USARTD0_DATA<br>
&nbsp;#define SERIAL_0_RXC_ISR ISR(USARTD0_RXC_vect)<br>
&nbsp;#define SERIAL_0_DRE_ISR ISR(USARTD0_DRE_vect)<br>
&nbsp;#define SERIAL_0_REMAP PORTD_REMAP /* define THIS to re-map the pins from 0-3 to 4-7 on serial port 0 */<br>
&nbsp;#define SERIAL_0_REMAP_BIT 4    /* the bit needed to remap the port if SERIAL_0_REMAP is defined */<br>
&nbsp;#define SERIAL_0_RX_PIN_INDEX 6 /* the pin number on the port, not the mapped digital pin number */<br>
&nbsp;#define SERIAL_0_TX_PIN_INDEX 7 /* the pin number on the port, not the mapped digital pin number */<br>
<br>
<br>
Similarly, for CPUs with a lot of USART options, you should be able to arbitrarily assign ANY USART to ANY pre-defined serial port.

<b>NOTE:</b>  you can use 'SERIAL_0' through 'SERIAL_3' which correspond to Serial0, Serial2, Serial3, and Serial4 objects, similar to the MEGA2560.  In the future, additional serial supports (up to 8) may be supported.
