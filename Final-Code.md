```java
//libraries

#include <Servo.h>  // include the servo librarie


// servos part

Servo motor;        // declare the servo
int pulsoMin = 650;  // Pulso en us para girar un ángulo de 0º
int pulsoMax = 2550;

// stepper weel part

int WIN1=  8;   //coil 1
int WIN2=  9;   //coil 2
int WIN3=  10;  //coil 3
int WIN4=  11;  //coil 4


    // coils pattern 

    int right [4][4] = //ths matrix define the activation of coils and with this, the behaboir of the stepper
    {
    {0, 0, 1, 1},  //1 and 2 coil activated
    {0, 1, 1, 0},  //2 and 3 coil activated
    {1, 1, 0, 0},  //3 and 4 coil activated
    {1, 0, 0, 1}   //4 and 1 coil activated
    };

     int left [4][4] = //ths matrix define the activation of coils and with this, the behaboir of the stepper
    {
    {1, 1, 0, 0},  //1 and 2 coil activated
    {0, 1, 1, 0},  //2 and 3 coil activated
    {0, 0, 1, 1},  //3 and 4 coil activated
    {1, 0, 0, 1}   //4 and 1 coil activated
    };

// stepper change the frame

int FIN1=  4;   //coil 1
int FIN2=  5;   //coil 2
int FIN3=  6;  //coil 3
int FIN4=  7;  //coil 4 


    // coils pattern 

    int frame [4][4] = //ths matrix define the activation of coils and with this, the behaboir of the stepper
    {
    {0, 0, 1, 1},  //1 and 2 coil activated
    {0, 1, 1, 0},  //2 and 3 coil activated
    {1, 1, 0, 0},  //3 and 4 coil activated
    {1, 0, 0, 1}   //4 and 1 coil activated
    };


// others

int boton=13;        // declare the button
int disparo;        // this int is the state of the button (shoot)
int Texp=0;         // this int is the time of exposition
int ldr=A0;         // LDR pin ANALOG PINS
int valor;          // LDR valor (brightness of the environment)



void setup() {
  
  pinMode(ldr,INPUT);          // declare the LDR as input
  Serial.begin(9600);          // inizialite the serial port
  pinMode(boton,INPUT_PULLUP); // declare the button as input and use the internal pullup resistor


  //servo pinmodes
  motor.attach(12,pulsoMin,pulsoMax);  // attach the pin 10 for the servo
  motor.write(0);

  //stepper wheel pinmodes
  pinMode(WIN1, OUTPUT);
  pinMode(WIN2, OUTPUT);
  pinMode(WIN3, OUTPUT);
  pinMode(WIN4, OUTPUT);

 //stepper frame pinmodes
  pinMode(FIN1, OUTPUT);
  pinMode(FIN2, OUTPUT);
  pinMode(FIN3, OUTPUT);
  pinMode(FIN4, OUTPUT);
}

void loop() {
  valor=analogRead(ldr);       //assign the value of VALOR to the read of LDR (ldr value)
  disparo=digitalRead(boton);
 // Serial.print("valor: ");     //print at serial Valor:
  Serial.println(valor);       //print at the serial the alue of LDR
 //delay(100); //the time that the arduino check the value, if is more, the response is more slow better if you dont put


// calculate the exposition time

  if(valor<200){  // change the exposition time according the LDR value             
    Texp=1000;
  }
  else if(201<valor){  // change the exposition time according the LDR value                      
    Texp=500;
  }
  //Serial.println(Texp);
  
  if(disparo==LOW){  //when you push the button the servo opens the pinhole 

 // 1.shoot 
    
  motor.write(29); 
  delay(Texp);            // the servo wait the time of exposition an then close again
  motor.write(0);

// 2.Move
  
   for (int i=0; i<512; i++){        //512 is the number of pulses to make one revolution, if you put 512, the weel makes 1 revolution
    for (int i = 0; i < 4; i++){     //in this for we go trough the array the first term of paso is the x of the array and the second the y
   digitalWrite(WIN1, left[i][0]);
   digitalWrite(WIN2, left[i][1]);
   digitalWrite(WIN3, left[i][2]);
   digitalWrite(WIN4, left[i][3]);
   delay(5);                        //this number is the speed of the weel
}}


// 3. Second shoot  

   motor.write(29);
   delay(Texp);            // the servo wait the time of exposition an then close again
   motor.write(0);


// 4. return to the start position   

  for (int i=0; i<512; i++){        //512 is the number of pulses to make one revolution, if you put 512, the weel makes 1 revolution
    for (int i = 0; i < 4; i++){     //in this for we go trough the array the first term of paso is the x of the array and the second the y
   digitalWrite(WIN1, right[i][0]);
   digitalWrite(WIN2, right[i][1]);
   digitalWrite(WIN3, right[i][2]);
   digitalWrite(WIN4, right[i][3]);
   delay(5);                        //this number is the speed of the weel
}}


// 5. Change the frame

 for (int i=0; i<512; i++){        //512 is the number of pulses to make one revolution, if you put 512, the weel makes 1 revolution
    for (int i = 0; i < 4; i++){     //in this for we go trough the array the first term of paso is the x of the array and the second the y
   digitalWrite(FIN1, left[i][0]);
   digitalWrite(FIN2, left[i][1]);
   digitalWrite(FIN3, left[i][2]);
   digitalWrite(FIN4, left[i][3]);
   delay(5);                        //this number is the speed of the weel
}}
  }
  }
```