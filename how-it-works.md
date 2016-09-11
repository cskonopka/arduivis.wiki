abstract
========
Within the Arduino environment, there are two main functions that are necessary for any Arduino sketch:

    void setup() & void loop()

These two functions work together to first initialize the necessary variables, modes, messages, etc. at the start of the program. After the setup function runs once, a continuous loop starts, allowing the user to actively control programmed events in the loop function. For this project, I will first work through the two main functions of the Arduino environment and specify lines of code that will be necessary for each sketch going forward. In this section I will layout the basis of how to establish, send and receive information from a serial port. After I have done that, I will delve deeper into how MaxMSP and Pure Data each handle this process individually.

void.setup()
========

There is one vital line of code that is necessary for each example within this project:

    Serial.begin(baudRate);

This function creates and opens a serial port on the Arduino so your computer can communicate with the program on the microcontroller. The information is speed is dictated by the baud which is the data rate in bits per second. For this project I chose to stick with 9600 as my standard baud since Pure Data and MaxMSP default to these bauds when using their respective objects.

    void setup()
    {
      // Available baud rates
      // 300, 600, 1200, 2400, 4800, 9600, 14400, 19200, 28800
      // 38400, 57600, or 115200

      // Create/open serial port  
      Serial.begin(9600);  
     }


void loop()
========
Within this function of the loop communication between a microcontroller and a programming language is established. It takes the form of either send  there are two main lines of code that dictate how information is read by the Arduino and how it is then sent out to a visual programming language. First, to send information to the Arduino, the function below needs to be initialized within the loop.

    Serial.parseInt();

After a serial port has been opened in the setup function, this Serial.parseInt() function is used to read the incoming information from the serial buffer. It is important to note that to properly utilize this function, the data being sent to the serial buffer must be converted from an ASCii value to an integer. Along with that, an ASCii stop byte must be added to the end of the converted message so it can be read correctly by the Arduino.

Next, to send out information from the Arduino to a programming environment, it must be written to the buffer. Note that MaxMSP and Pure Data each handle this operation differently and if mixed up the buffer will not write the data properly.


reference links
========

[arduino - setup](http://arduino.cc/en/Reference/Setup)

[arduino-serial](http://arduino.cc/en/Serial/begin)