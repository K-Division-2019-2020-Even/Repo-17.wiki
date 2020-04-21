# Program 

#include<Stepper.h>
 
const int steps Per Revolution=200; //change thist of it the number of stepsper revolution

//for your motor
 
//initialize the stepper library onpinion through 11:

SteppermyStepper(stepsPerRevolution,7,8,9,10);



voidsetup(){

Serial.begin(9600);
 
Serial.begin(9600);
 
//set the speed at 60rpm:

myStepper.setSpeed(60);
 
//initialize the serialport:
 
Serial.begin(9600);
 
pinMode(3,INPUT);
 
pinMode(12,OUTPUT);
 
pinMode(11,OUTPUT);
 
pinMode(7,OUTPUT);
 
pinMode(8,OUTPUT);
 
pinMode(9,OUTPUT);
 
pinMode(10,OUTPUT);

}
 
voidloop(){
 
intIR_state=digitalRead(3);
 
//put your main code here,to run repeatedly:

Serial.println(IR_state);

if(IR_state==0)

{

//step one revolution in the other direction:

Serial.println("counterclockwise");

myStepper.step(-stepsPerRevolution);

delay(500);

digitalWrite(11,LOW);

digitalWrite(12,LOW);

digitalWrite(7,LOW);

digitalWrite(8,LOW);

digitalWrite(9,LOW);

digitalWrite(10,LOW);

}

if(IR_state==1)

{

//step one revolution in one direction:

Serial.println("clockwise");

myStepper.step(stepsPerRevolution);

delay(500);

digitalWrite(11,HIGH);

digitalWrite(12,HIGH);

digitalWrite(7,HIGH);

digitalWrite(8,HIGH);

digitalWrite(9,HIGH);

digitalWrite(10,HIGH);

}

}