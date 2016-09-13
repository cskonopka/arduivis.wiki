arduivisPD is a template paradigm that streamlines the interconnectivity potential of an Arduino with Pure Data.

# how to use the template

1. Press "device" to find the correct device number and type the number into the number box above "open" to make the connection; wait 2 seconds

    ![](http://i.imgur.com/0B7Xk45.png)

2. Start polling.

    ![](http://i.imgur.com/Yox4Zdx.png)

3. You're done!

At this point the data should be flowing between PD and the Arduino, providing a real-time link for rapid-prototyping. 

* waiting 2 seconds sounds absurd, but it helps ensure that the connection is made. When there is a large number of inputs sometimes the serial protocol takes a little longer to establish itself

# Example Template

![](http://i.imgur.com/bT570ty.png)