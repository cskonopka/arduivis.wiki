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

how to use the template
========

![](http://i.imgur.com/wGO401Q.png)

1. Press "update: to refresh the menu & select the board connected; wait 2 seconds

    ![](http://i.imgur.com/k2vZduy.png)

2. Start polling

    ![](http://i.imgur.com/Z6Y4h45.png)

3. You're done!

At this point the data should be flowing between Max and the Arduino, providing a real-time link for rapid-prototyping. 

* waiting 2 seconds sounds absurd, but it helps ensure that the connection is made. When there is a large number of inputs sometimes the serial protocol takes a little longer to establish itself