## code:
#include <Servo.h>

const int buzzer = 10; //buzzer to arduino pin 9

int ledPin = 13;

int val = 0;     // variable for reading the pin st

Servo myservo;  // create servo object to control a servo
               // a maximum of eight servo objects can be created


int pos = 0;    // variable to store the servo position

void setup()

{
    
pinMode(ledPin, OUTPUT);

pinMode(buzzer, OUTPUT); // Set buzzer - pin 9 as an output

myservo.attach(9);

Serial.begin(9600);

pinMode(12,OUTPUT);

// attaches the servo on pin 9 to the servo object

}


void loop()

{

 for(pos = 0; pos < 180; pos += 1)  // goes from 0 degrees to 180 degrees

 {                                  // in steps of 1 degree

   
myservo.write(pos);
   
digitalWrite(12,HIGH);
   
delay(10);
   
digitalWrite(12,LOW);// tell servo to go to position in variable 'pos'
   
delay(15);                       // waits 15ms for the servo to reach the position
 
}

 for(pos = 180; pos>=1; pos-=1)     // goes from 180 degrees to 0 degrees

 {                                

myservo.write(pos);              // tell servo to go to position in variable 'pos'
   

delay(15);

digitalWrite(ledPin, LOW);

tone(buzzer, 1000); // Send 1KHz sound signal...

delay(1000);// ...for 1 sec
 
digitalWrite(ledPin, HIGH);

noTone(buzzer);     // Stop sound...

delay(1000);        // ...for 1sec 

// waits 15ms for the servo to reach the position

}
   

digitalWrite(ledPin, LOW);

tone(buzzer, 1000); // Send 1KHz sound signal...

delay(1000);// ...for 1 sec
 

digitalWrite(ledPin, HIGH);

noTone(buzzer);     // Stop sound...

delay(1000);        // ...for 1sec 

}

## circuit:
![circuit](https://github.com/K-Division-2019-2020-Even/Repo-17/blob/master/screenshot%20circuit.png)

## simulation:
[https://www.tinkercad.com/things/egrw2eB4OSe-titration-circuit/editel](https://www.tinkercad.com/things/egrw2eB4OSe-titration-circuit/editel)