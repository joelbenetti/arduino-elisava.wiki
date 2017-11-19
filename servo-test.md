## In this page we learn how to control one sevo motor

![](https://github.com/joelbenetti/arduino-elisava/blob/master/servo%20montaje.PNG)

```java
// include the servo librarie
#include <Servo.h>

//declare the servo with one name that you chose
Servo motor;


void setup() {

  //start the serial to see the position if you want
  Serial.begin(9600);

  //declre the pin that te servo will be conected
  motor.attach(10);
  
  //the motor start at her 0º position
  motor.write(0);
}

void loop() {

  //the motor goes to the 90º of 180º
  motor.write(90);

  //the motor waits 1 second
  delay(1000);

   //the motor comes again at 0º position
   motor.write(0);

   //the motor waits 1 second
   delay(1000);

}
```

you can put a smallest delay but if you put a too small delay the servo don't works good, you can get the maximum speed controling the positions wit one if. If position == 90 comes to 0.