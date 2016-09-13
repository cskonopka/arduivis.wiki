## Inputs

### single input formatting


### multiple input formatting


## Outputs

### single output formatting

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
        // [comport] object
        // to Pure Data, from Arduino    
          Serial.println(lp); 
      }
    
      // Loop #2
      // Decremental Loop  
      for(lp = 255; lp>=0; lp--)    // Create decremental loop
      {
        // Deremental loop values to LED
        // Controls PWM fade      
          analogWrite(3,lp);   
    
        // Decremental loop values to serial buffer
        // [comport] object
        // to Pure Data, from Arduino     
          Serial.println(lp);  
      }
    }

![](http://i.imgur.com/jF7DygW.png)

### multiple output formatting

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
          analogWrite(5, lp - 13);
          analogWrite(6, lp + 47);
          analogWrite(9, lp - 60);
    
          // Incremental loop values to serial buffer
          // [comport] object
          // to Pure Data, from Arduino
            Serial.print(lp);
            Serial.print(" ");         
            Serial.print(lp - 13);
            Serial.print(" ");         
            Serial.print(lp + 47);
            Serial.print(" ");         
            Serial.println(lp - 60);
                  
        delay(10);
      }
    
      // Loop #2
      // Decremental Loop
      for(lp = startDecrement; lp > decrementLoopRange; lp--)    
      {
        // Deremental loop values to LED
        // Controls fade of 4 LEDs
          analogWrite(3, lp);    
          analogWrite(5, lp - 13);
          analogWrite(6, lp + 47);
          analogWrite(9, lp - 60);
    
          // Decremental loop values to serial buffer
          // [comport] object
          // to Pure Data, from Arduino  
            Serial.print(lp);    
            Serial.print(" ");         
            Serial.print(lp - 13);
            Serial.print(" ");         
            Serial.print(lp + 47);
            Serial.print(" ");         
            Serial.println(lp - 60);
      
        delay(10);
      }
    }

![](http://i.imgur.com/C6qpq1A.png)