## code:
const int buzzer = 9; //buzzer to arduino pin 9

int ledPin = 13;

int val = 0;     // variable for reading the pin status

void setup()

{

  pinMode(ledPin, OUTPUT);

  pinMode(buzzer, OUTPUT); // Set buzzer - pin 9 as an output
      
} 

void loop()

{

  digitalWrite(ledPin, LOW);

  tone(buzzer, 1000); // Send 1KHz sound signal...

  delay(1000);// ...for 1 sec
 

   digitalWrite(ledPin, HIGH);

  noTone(buzzer);     // Stop sound...

  delay(1000);        // ...for 1sec 

}

## circuit:

![https://github.com/K-Division-2019-2020-Even/Repo-17/blob/master/Screenshot%20(471).png](https://github.com/K-Division-2019-2020-Even/Repo-17/blob/master/Screenshot%20(471).png)

## simulation:
[https://www.tinkercad.com/things/iJ7vBRe9tri-magnificent-lappi/editel](https://www.tinkercad.com/things/iJ7vBRe9tri-magnificent-lappi/editel)