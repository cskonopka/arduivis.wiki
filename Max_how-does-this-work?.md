<h3 align="center">
  <img src="http://i.imgur.com/VAooaxY.png"/>
</h3>


# interface

![](http://i.imgur.com/gHJDoOm.png)

- i: number of inputs
- o: number of outputs
- create template: dynamically renders a new template
- open: observe newly rendered template code
- save: save the newly rendered code to disk
- clear: removes the newly rendered code from the buffer
- wipe: removes arduivis template from the patcher

# how to create an arduivis template

1. Select the amount of inputs/outputs needed for your project

    ![](http://i.imgur.com/RnDj31i.png)

2. Create template

     ![](http://i.imgur.com/3J5xe4W.png)

3. You're done! A newly created template, based on the amount of inputs/outputs, will be dynamically created. In this case it is 1-input/1-output.

     ![](http://i.imgur.com/8lkGkaL.png)

When a template is created, the number of inputs and outputs are dynamically created in MaxMSP. Simultaneously an Arduino script is created based on the number of inputs/outputs provided. At this point it is a clean slate so the user can decided to either use MaxMSP as their tool to test a project. The code created for the template above is pasted below.

    void setup(){
     Serial.begin(9600);
    }
    void loop(){
     int ardvFromMax0 = Serial.parseInt();
     Serial.println(ardvFromMax0);
    }; 

# how to use the template

![](http://i.imgur.com/wGO401Q.png)

1. Press "update: to refresh the menu & select the board connected; wait 2 seconds

    ![](http://i.imgur.com/k2vZduy.png)

2. Start polling

    ![](http://i.imgur.com/Z6Y4h45.png)

3. You're done!

At this point the data should be flowing between Max and the Arduino, providing a real-time link for rapid-prototyping. 

* waiting 2 seconds sounds absurd, but it helps ensure that the connection is made. When there is a large number of inputs sometimes the serial protocol takes a little longer to establish itself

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

![](http://i.imgur.com/90hCLt4.png)

    void setup(){
     Serial.begin(9600);
    }
    void loop(){
     int ardvFromMax0 = Serial.parseInt();
    }; 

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

To format a single message, it's easy. All you need to do is create the line of code below, a print message with carriage return (Serial.println). This ensures that the stream of data is read sequentially whereas using (Serial.print) will continually group the values and it becomes a lot more difficult to parse the necessary information. Below is a code example using a loop to increase and decrease the PWM of an LED while using "Serial.println" to send the data from the Arduino to Max followed by the corresponding image.

    void setup() 
    {
      // Create/open serial port  
      Serial.begin(9600);      
    
      // Define LED mode 
      // PWM LED    
      pinMode(3, OUTPUT);
    }
    
    void loop() 
    { 
      // Loop variables  
      int lp = 0; 
      
      // Loop #1  
      // Incremental Loop
      for(lp = 0; lp<=255; lp++)         // Create incremental loop
      {
        // Incremental loop values to LED
        // Controls PWM fade
        analogWrite(3,lp);
    
        // Incremental loop values to serial buffer
        // [serial] object
        // to MaxMSP, from Arduino    
        Serial.println(lp); 
    
        delay(10);
      }
    
      // Loop #2
      // Decremental Loop  
      for(lp = 255; lp>=0; lp--)    // Create decremental loop
      {
        // Deremental loop values to LED
        // Controls PWM fade      
        analogWrite(3,lp);   
    
        // Decremental loop values to serial buffer
        // [serial] object
        // to MaxMSP, from Arduino     
        Serial.println(lp);  
    
        delay(10);
      }
    }

![](http://i.imgur.com/Cn0jKll.png)

### multiple output messages

    void setup() 
    { 
      // Create/open serial port
      Serial.begin(9600);  
    
      // Define LED mode 
      // PWM LED  
      pinMode(3, OUTPUT);     
      pinMode(5, OUTPUT);     
      pinMode(6, OUTPUT);     
      pinMode(9, OUTPUT);     
    }
    
    void loop() 
    { 
      // Loop variables
      int lp;
      int startIncrement = 0; 
      int incrementLoopRange = 255; 
      int startDecrement = 255;
      int decrementLoopRange = 0;
            
    
      // Loop Function        
      lp = loopSystem(startIncrement, incrementLoopRange, startDecrement,     decrementLoopRange);
    
    }
    
    int loopSystem(int startIncrement, int incrementLoopRange, int startDecrement, int    decrementLoopRange)
    {
      int lp;
    
      // Loop #1
      // Incremental Loop
      for(lp = startIncrement; lp < incrementLoopRange; lp++)         
      {
        // Incremental loop values to LED
        // Controls fade of 4 LEDs
        analogWrite(3, lp);    
        analogWrite(5, lp);
        analogWrite(6, lp);
        analogWrite(9, lp);
    
          // Incremental loop values to serial buffer
          // [serial] object
          // to MaxMSP, from Arduino
          Serial.print(lp);
          Serial.print(" ");
          Serial.print(lp);
          Serial.print(" ");
          Serial.print(lp);
          Serial.print(" ");
          Serial.println(lp);
    
            delay(10);
      }
    
      // Loop #2
      // Decremental Loop
      for(lp = startDecrement; lp > decrementLoopRange; lp--)    
      {
        // Deremental loop values to LED
        // Controls fade of 4 LEDs
        analogWrite(3, lp);    
        analogWrite(5, lp);
        analogWrite(6, lp);
        analogWrite(9, lp);
    
          // Decremental loop values to serial buffer
          // [serial] object
          // to MaxMSP, from Arduino  
          Serial.print(lp);    
          Serial.print(" ");      
          Serial.print(lp);
          Serial.print(" ");      
          Serial.print(lp);
          Serial.print(" ");      
          Serial.println(lp);
    
            delay(10);
      }
    }
![](http://i.imgur.com/yb8qCiI.png)