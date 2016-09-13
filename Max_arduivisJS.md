![](http://i.imgur.com/VAooaxY.png)

abstract
========
arduivisJS is a Javascript factory object that dynamically creates MaxMSP patches and Arduino code to accommodate the newly created patch. This is a project within the arduivis scope but it specifically deals with dynamic code/patch creation for MaxMSP and an Arduino.

interface
========
![](http://i.imgur.com/gHJDoOm.png)

- i: number of inputs
- o: number of outputs
- create template: dynamically renders a new template
- open: observe newly rendered template code
- save: save the newly rendered code to disk
- clear: removes the newly rendered code from the buffer
- wipe: removes arduivis template from the patcher


how to create an arduivis template
========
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

