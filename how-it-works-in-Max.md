# Example Template

![](http://i.imgur.com/kPm10Kc.png)

## Inputs

![](http://i.imgur.com/Gt5pagC.png)

  Within Max, the most efficient way to create an input(s) is to follow. The whole design revolves around using the [metro] object as the main polling source of the incoming data. Once enabled, this ensures that the data coming from Max, and going to a microcontroller, is properly timed. The caveat though is if the [metro] is too fast it will clog the [serial] object and you will need to restart the object, clearing the buffer. This being said, I suggest not going below "50" milliseconds for the [metro] object. Now, to make sure that the data is being sent to the [serial] object at the correct rate, the [atoi] object is used but not in the traditional fashion. Normally one may just send data through [atoi] to be read by the microcontroller while polling but this causes time clashes which eventually clogs the [serial] object. The solution to this is sending data (i.e. sliders [pak] slider data) the rightmost inlet of the [atoi] object which holds incoming data until it is triggered via the leftmost outlet. This is relative to how [pack] works vs [pak] in terms of managing packets of numbers and the way they are updated in the buffer. And to clarify, [pak] is used instead of [pack] so that each data input updates the buffer instead of creating a third point the metro needs to trigger. This is to eliminate the amount of clocks, therefore promoting more efficiency within the system.  

  So, by using the [metro] to poll the [serial] object and the [atoi] simultaneously you drastically decrease the probability of overloading the buffer, therefore creating a new level of stability. Lastly, the [append 10] is used to create a carriage return for each new data packet so it can be correctly read as a series of numbers in the serial buffer versus a continual string. Parsing strings with a serial buffer is a different matter since each letter then has to be grouped and deciphered.  

![](http://i.imgur.com/GIpPAKB.png)

  How the data is sent to the Arduino is a lot easier and revolves around the idea of how messages are grouped in the stack using the carriage return mentioned above. For each stream of data (i.e. slider) going to the serial buffer of the Arduino, a specific function is needed within the "loop" section of the code.

    Serial.parseInt();

  What this does is parse an individual integer from the buffer. So if you had one slider, you would just need one line of "Serial.parseInt();". If you had two sliders, you would need two "Serial.parseInt();" lines, so on and so forth. Below is an example of two sliders being packed using [pak] and the corresponding Arduino code which reads these two sliders. From here, this code can be used for anything from controlling motors, LEDs, algorithm prototypes, etc.


### single-input formatting



### multiple-input formatting 

![](http://i.imgur.com/T4coDHu.png)

    void setup(){
     Serial.begin(9600);
    }
    void loop(){
     int ardvFromMax0 = Serial.parseInt();
     int ardvFromMax1 = Serial.parseInt();
    }; 


## Outputs

Creating outputs so that data from an Arduino can be read in Max is a lot easier but there is one caveat that needs to be understood and that is the use of the comma. Within Max the comma, due to how the ASCii is read, creates an extra placeholder which can create issues when packing several numbers you want to then use in Max. Instead of doubling the amount of output data, the way around this is just to add a space to a message that comes before a message with a carriage return. This being said, this formatting is very important with larger groupings but there is also a specific way single messages need to be formatted. 

Parsing the values in Max is a different story in general since you need to convert the ASCii into an integer by reading the streaming values for carriage returns and grouping them properly. Then from there converting them from a symbol and finally into a tangible integer which can be used in Max. This formatting was originally created by cycling74 as part of their [serial] object help-file. No matter what, this is a necessary step to reading the values coming form the Arduino. The only thing that changes is how many values are to be unpacked from the buffer based on how many you sent out using the print messages in the Arduino code. This is where the comma-concept mentioned above comes into play. Below are two sections which breakdown how single and multiple output styles work.

### single output messages

To format a single message, it's easy. All you need to do is create the line of code below, a print message with carriage return (Serial.println). This ensures that the stream of data is read sequentially whereas using (Serial.print) will continually group the values and it becomes a lot more difficult to parse the necessary information. Below is a code example using a loop to increase and decrease the PWM of an LED while using "Serial.println" to send the data from the Arduino to Max followed by the 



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