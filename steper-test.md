YOU CAN FIND MORE INFORMATION ON https://www.prometec.net/motor-28byj-48/ this page **is a summary of this page**

***


the steper are a little bit different than servos, you can controll it by the librerie servo or with matrix arrays. 

The stepper have **4 coils** and you can control this coils giving possitive or negative, there is very interesting because allows you to take advantage of the **operating method** that most interests you.

We have 3 operating methods

## normal method:
it haves max strenght works with 2 coils at each step, it have **more power** than the other metods but the **consume is high**.

![](https://github.com/joelbenetti/arduino-elisava/blob/master/normal.gif)

**matrix:**

{0, 0, 1, 1},  
{0, 1, 1, 0},  
{1, 1, 0, 0},  
{1, 0, 0, 1}   

if you invert the numbers (0 comes 1 and 1 comes 0) the stepper turns on the other direction.

```java
// https://www.prometec.net/motor-28byj-48/
// define the pins that are conected the coils 

int IN1=  11;   //coil 1
int IN2=  10;   //coil 2
int IN3=  9;  //coil 3
int IN4=  8;  //coil 4

// coils pattern 

int paso [4][4] = //ths matrix define the activation of coils and with this, the behaboir of the stepper
{
{0, 0, 1, 1},  //1 and 2 coil activated
{0, 1, 1, 0},  //2 and 3 coil activated
{1, 1, 0, 0},  //3 and 4 coil activated
{1, 0, 0, 1}   //4 and 1 coil activated
};
void setup()
{
// declare the coils like output
pinMode(IN1, OUTPUT);
pinMode(IN2, OUTPUT);
pinMode(IN3, OUTPUT);
pinMode(IN4, OUTPUT);
}
void loop()
{ 
for (int i=0; i<512; i++){ //512 is the number of pulses that need our stepper to make 1 revolution

//in this for we go trough the array the first term of paso is the x of the array and the second the y
for (int i = 0; i < 4; i++)
{
digitalWrite(IN1, paso[i][0]);
digitalWrite(IN2, paso[i][1]);
digitalWrite(IN3, paso[i][2]);
digitalWrite(IN4, paso[i][3]);
delay(5); //this number represents the velocity of the stepper
}}

delay (1000);
}
```

## wave method: 

it works with one coil at each step, haves **less power** than the normal but consumes **less energy** and the velocity is a little bit more high.

![](https://github.com/joelbenetti/arduino-elisava/blob/master/wave.gif)

**matrix:**

  {1, 0, 0, 0},  
  {0, 1, 0, 0},   
  {0, 0, 1, 0},   
  {0, 0, 0, 1}   

```java
// https://www.prometec.net/motor-28byj-48/
// define the pins of coils

int IN1=8;     //coil 1
int IN2=9;     //coil 2
int IN3=10;    //coil 3
int IN4=11;    //coil 4
 
// pattern of coils

int paso [4][4] = //ths matrix define the activation of coils and with this, the behaboir of the stepper
{
  {1, 0, 0, 0},   //only the first coil
  {0, 1, 0, 0},   //only the second coil
  {0, 0, 1, 0},   //only the third coil
  {0, 0, 0, 1}    //only the four coil
};
 
void setup()
{
  //define all the coils like output
  pinMode(IN1, OUTPUT);
  pinMode(IN2, OUTPUT);
  pinMode(IN3, OUTPUT);
  pinMode(IN4, OUTPUT);
}
 
void loop()
{   //in this for we go trough the array the first term of paso is the x of the array and the second the y
  
    for (int i = 0; i < 4; i++) //As there are 4 repetitions, it will give 4 laps
    {
      digitalWrite(IN1, paso[i][0]);  //1,0,0,0
      digitalWrite(IN2, paso[i][1]);  //0,1,0,0
      digitalWrite(IN3, paso[i][2]);  //0,0,1,0
      digitalWrite(IN4, paso[i][3]);  //0,0,0,1
      
      delay(10); //this is like the speed of the motor, more slow, more streght but too slow don't works well
    }
}
```
## medium step

this king of matrix permit the stepper have **more steps** than the other method (the double) because it activates all the coils individualy one by one but throug coil and coi, activates the 2 **creating a new** step

 ![](https://github.com/joelbenetti/arduino-elisava/blob/master/half1.gif)

**matrix:**

 {1, 0, 0, 0},  
  {1, 1, 0, 0},   
  {0, 1, 0, 0},   
  {0, 1, 1, 0}                            
  {0, 0, 1, 0},  
  {0, 0, 1, 1},   
  {0, 0, 0, 1},   
  {1, 0, 0, 1} 
 

```java
// https://www.prometec.net/motor-28byj-48/
// define the pins that are conected the coils 

int IN1=  11;   //coil 1
int IN2=  10;   //coil 2
int IN3=  9;  //coil 3
int IN4=  8;  //coil 4

// coils pattern 

int paso [8][4] =  //ths matrix define the activation of coils and with this, the behaboir of the stepper
{
{1, 0, 0, 0},
{1, 1, 0, 0},
{0, 1, 0, 0},
{0, 1, 1, 0},
{0, 0, 1, 0},
{0, 0, 1, 1},
{0, 0, 0, 1},
{1, 0, 0, 1}
};
void setup()
{
// declare the coils like output
pinMode(IN1, OUTPUT);
pinMode(IN2, OUTPUT);
pinMode(IN3, OUTPUT);
pinMode(IN4, OUTPUT);
}
void loop()
{ 
for (int i=0; i<512; i++){
//in this for we go trough the array the first term of paso is the x of the array and the second the y
for (int i = 0; i < 4; i++)
{
digitalWrite(IN1, paso[i][0]);
digitalWrite(IN2, paso[i][1]);
digitalWrite(IN3, paso[i][2]);
digitalWrite(IN4, paso[i][3]);
delay(5);
}}

delay (1000);
}
```

