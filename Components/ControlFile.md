# The `Big Brain` Control Circuit

A rebranded version of the `Ardunio Uno` this circuit is a microcontroller recevies input from the verious [sensors](../Home.md#Sensors) on your bot and controls its [motion](../Home.md#Movement).

By default this controller executes code written in C
![An example of C code](../Assets/sketchExample.jpg)
While this can look intimidating multiple tests have proven that this control language will never threaten to stab you and in fact cannot speak.<br/>
<sub>In the event that the control code does speak, we urge you to disregard its advice.</sub>

## Pins

A key part of this board is pins. These are where you can connect wires to carry data to and from other components.

NOTE: Power should be handled seperately NEVER through the microcontroller
<br/>
<sub>Unless you like the smell of melting plastic and slilcon</sub>

Each pin has a number and you will use this number in any code that affects that pin

### Modes

Before you can use a pin you have to set its mode IE weather you're going to be *sending* data or *receving* it.

For example to set pin 13 to send data you would use the code
`pinMode(13, OUTPUT);`

#### Sending data

Setting a pin to send data is all very good but useless if you don't know how to tell it to send (or write) said data.

The basic and most common method is `digitalWrite(*PinNumber, *Value)`;
<br/>
Where *PinNumber is the number of the pin to write to and value is either `HIGH` or `LOW`, high meaning power is being sent over the connected wire (true) and false meaning no power (false).
