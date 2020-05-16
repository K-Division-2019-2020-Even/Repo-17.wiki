## code:
#include <Servo.h>

Servo myservo;       // create servo object to control a servo
                    // a maximum of eight servo objects can be created

int pos = 0;       // variable to store the servo position

void setup()

{

 myservo.attach(9);

  Serial.begin(9600);

pinMode(12,OUTPUT);

// attaches the servo on pin 9 to the servo object

}

void loop()

{

  for(pos = 0; pos < 180; pos += 1)      // goes from 0 degrees to 180 degrees

 {                                      // in steps of 1 degree

   myservo.write(pos);                 // tell servo to go to position in variable 'pos'

  delay(15);                            // waits 15ms for the servo to reach the position

 }

 for(pos = 180; pos>=1; pos-=1)       // goes from 180 degrees to 0 degrees

 {                                

   myservo.write(pos);                // tell servo to go to position in variable 'pos'
    
   delay(15);                         // waits 15ms for the servo to reach the position

 }

   digitalWrite(12,HIGH);

  delay(1000);                   // ...for 1 sec
 
   digitalWrite(12, LOW);
     
  delay(1000);                     // ...for 1sec 

}


## circuit:
![https://github.com/K-Division-2019-2020-Even/Repo-17/blob/master/Screenshot%20(469).png](https://github.com/K-Division-2019-2020-Even/Repo-17/blob/master/Screenshot%20(469).png)

## simulation:

[https://www.tinkercad.com/things/btbey9qJufj-surprising-esboo-turing/editel?tenant=circuits](https://www.tinkercad.com/things/btbey9qJufj-surprising-esboo-turing/editel?tenant=circuits)