### **On this page we make the shutter of the camera to check if the components works like we like:**

![](https://github.com/joelbenetti/arduino-elisava/blob/master/ldrmixed.png)

```java


#include <Servo.h>  // include the servo librarie

Servo motor;        // declare the servo

int boton=8;        // declare the button

int disparo;        // this int is the state of the button (shoot)

int Texp=0;         // this int is the time of exposition

int ldr=A5;         // LDR pin ANALOG PINS

int valor;          // LDR valor (brightness of the environment)

int led=13;         // LED pin, the leds advert if the obturator are open or closed.
int led2=12;

void setup() {
  pinMode(ldr,INPUT);          // declare the LDR as input
  
  Serial.begin(9600);          // inizialite the serial port
  
  pinMode(led,OUTPUT);          // declare the led as output (red STOP)
  
  pinMode(led2,OUTPUT);        // declare the led2 as output (green START)
  
  pinMode(boton,INPUT_PULLUP); // declare the button as input and use the internal pullup resistor
  
  motor.attach(10);            // attach the pin 10 for the servo
  
}

void loop() {
  valor=analogRead(ldr);       //assign the value of VALOR to the read of LDR (ldr value)
  
  disparo=digitalRead(boton);  //assing disparo like the state of the button
  
  digitalWrite(led2,HIGH);     //get high the led that indicates that you can move the camera
  
 // Serial.print("valor: ");     //print at serial Valor:
 // Serial.println(valor);       //print at the serial the alue of LDR

 
 //delay(100);    //the time that the arduino check the value, if is more, the response is more slow better if you dont put

  if(valor<200){  // change the exposition time according the LDR value             
    Texp=1000;
  }
  else if(201<valor){  // change the exposition time according the LDR value                      
    Texp=500;
  }
  Serial.println(Texp);
  
  if(disparo==LOW){          //when you push the button the servo opens the pinhole 
    
  motor.write(0);            // 0 in this case is the position that the servo don't cover the pinhole
  
  digitalWrite(led,HIGH);    // STOP
  
  digitalWrite(led2,LOW);    // Low START 
  
  delay(Texp);               // the servo wait the time of exposition an then close again
  
  digitalWrite(led,LOW);
  
  motor.write(60);
  }
  }