Once the amount of inputs are determined for the project, they are dynamically created when instantiating a new template. When the inputs are created, Arduino code is also created which provides a interaction-hook for a programming language. The selected language can then send data from it's environment to a microcontroller via a serial buffer. 



In this function, there are two main lines of code that dictate how information is read by the Arduino and how it is then sent out to a visual programming language. First, to send information to the Arduino, the function below needs to be initialized within the loop.

Serial.parseInt();
After a serial port has been opened in the setup function, this Serial.parseInt() function is used to read the incoming information from the serial buffer. It is important to note that to properly utilize this function, the data being sent to the serial buffer must be converted from an ASCii value to an integer. Along with that, an ASCii stop byte must be added to the end of the converted message so it can be read correctly by the Arduino.

