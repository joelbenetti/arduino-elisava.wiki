### **In this page we learn how control some component depending of the value of the LDR, the led comes high or low depending of the light of the environment (like automatic car lights).**

![](https://github.com/joelbenetti/arduino-elisava/blob/master/lrdarduino.png)

```java
int ldr=A5;       //LDR pin ANALOG PINS

int valor;        //LDR valor (brightness of the environment)

int led=8;        //LED pin

void setup() {
  pinMode(ldr,INPUT);          //declare the LDR as input
  
  Serial.begin(9600);          //inizialite the serial port
  
   pinMode(led,OUTPUT);        //declare the led as output
}

void loop() {
  valor=analogRead(ldr);       //assign the value of VALOR to the read of LDR (ldr value)
  
  Serial.print("valor: ");     //print at serial Valor:
  
  Serial.println(valor);       //print at the serial the alue of LDR
  
  //delay(100);                //the time that the arduino check the value, if is more, the response is better if you dont put.
  
  if(valor>200){               //if VALOR is >100 the led becomes HIGH
    digitalWrite(led,LOW);
  }
  else{                        //else the led comes LOW
    digitalWrite(led,HIGH);
  }
}