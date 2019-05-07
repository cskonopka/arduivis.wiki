arduivis is a bi-directional communication paradigm for programming languages & microcontrollers. The purpose of this project is to explore and expand the interconnectivity possibilities of music, art, and science. The general idea revolves around using an Arduino, or a microcontroller with serial capability, as a communication hub. This hub can be programmed to handle several types of interactions from a selected programming language. 

# Widget
![arduivis-widget](https://i.ibb.co/jLYPK9C/arduivis-widget.png)

* i (inputs) - The number of inputs, going from Max to Arduino
* o (outputs) - The number of outputs, going from Arduino to Max
* create - Create a new arduivis instance based on the number of i/o's
* code - View generated Arduino code
* save - Save new Arduino code
* clear - Clear arduivis instance and generated code

## Generated Max patch and Arduino code
![arduivis-codegen-export](https://i.ibb.co/VDhNRg4/arduivis-codegen-export.png)

## Max patch
![arduivis-codegen-max](https://i.ibb.co/kDnxYgr/arduivis-codegen-max.png)

## Arduino code
![arduivis-codegen-arduino](https://i.ibb.co/hVN9yD0/arduivis-codegen-arduino.png)

## Inputs (Correlation between Max & Arduino)
![arduivis-codegen-inputs](https://i.ibb.co/XCS9wQs/arduivis-codegen-inputs.png)

## Outputs (Correlation between Max & Arduino)
![arduivis-codegen-outputs](https://i.ibb.co/7jRtBRC/arduivis-codegen-outputs.png)

# Max patch
![arduivis-codegen-max](https://i.ibb.co/kDnxYgr/arduivis-codegen-max.png)

## Board setup
![arduivis-codegen-boardsetup](https://i.ibb.co/Rz86J27/arduivis-codegen-boardsetup.png)

**update** - Update the [umenu] with available boards.

**umenu** - Select the board.

## Input parsing
![arduivis-codegen-inputparse](https://i.ibb.co/3Bspdfx/arduivis-codegen-inputparse2.png)

**[pak]** - Pack data streams into a single data packet. Each item to be packed equals a line for *Serial.parseInt()* within the Arduino sketch.

*Example:* 

*[pak 0 0 0 0]*

```
int ardvFromMax0 = Serial.parseInt();
int ardvFromMax1 = Serial.parseInt();
int ardvFromMax2 = Serial.parseInt();
int ardvFromMax3 = Serial.parseInt();
```

**[qmetro]** - Master clock for controlling the flow of data between Max and the Arduino. The slowest rate available is *50 milliseconds*, going below that will cause the Serial buffer to back up.

**[atoi]** - Converts the incoming [pak] data from ASCII to an int so the Arduino can read it. Send data to the rightmost inlet of the [atoi] object; incoming data waits until being triggered by the [qmetro] pulses going to the leftmost inlet. 

**[append 10]** - Adds a carriage return to the newly created int, creating a single data packet that can be read by the Arduino via the Serial.parseInt() function versus being interpreted as a stream of chars. 

## Output parsing
![arduivis-codegen-ouptutparse](https://i.ibb.co/rvBbrk2/arduivis-codegen-ouptutparse2.png)

**[sel 13 10]** - Receive a data stream through [serial] and from the Arduino. The rightmost outlet loads the [zl group 1000] object with a data packet. Every time a carriage return is detected, the leftmost outlet triggers the [zl group 1000] object. Data does not move to [iota] until a carriage return triggers it.

**[zl group 1000]** - Output a list after N items are received. The number *1000* determines the largest data packet it will output. The large number is used as an output buffer as to not choke the output stream from [serial].

**[iota]** - Converts integers to UTF-8 (Unicode) characters that acts as a *symbol*.

**[fromsymbol]** - Convert a *symbol* into numbers/messages.

**[unpack]** - Break the stream of data into individual messages.

*Example*

*[unpack 0 0 0 0 0 0 0]*

``` 
Serial.print(ardvFromMax0);
Serial.print(ardvFromMax1);
Serial.print(ardvFromMax2);
Serial.print(ardvFromMax3);
Serial.print(ardvFromMax4);
Serial.print(ardvFromMax5);
Serial.println(ardvFromMax6);
```