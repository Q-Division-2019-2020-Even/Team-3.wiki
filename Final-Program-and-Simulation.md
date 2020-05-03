#include <Servo.h>

int sum = 0;

int frequency = 0;

int i = 0;

int j = 0;

int k = 0;

int wavelenght = 0;

long readUltrasonicDistance(int triggerPin, int echoPin)

{

  pinMode(triggerPin, OUTPUT);  // Clear the trigger

  digitalWrite(triggerPin, LOW);

  delayMicroseconds(2);

  // Sets the trigger pin to HIGH state for 10 microseconds

  digitalWrite(triggerPin, HIGH);

  delayMicroseconds(10);

  digitalWrite(triggerPin, LOW);

  pinMode(echoPin, INPUT);

  // Reads the echo pin, and returns the sound wave travel time in microseconds

  return pulseIn(echoPin, HIGH);

}

Servo servo_11;

int counter;

int counter2;

void setup()

{

  Serial.begin(9600);

  pinMode(7, OUTPUT);

  pinMode(8, OUTPUT);

  pinMode(9, OUTPUT);

  pinMode(10, OUTPUT);

  servo_11.attach(11);

  pinMode(3, OUTPUT);

  pinMode(5, OUTPUT);

  pinMode(6, OUTPUT);

}

void loop()

{

  // To set the operation

  sum = 1;

  // helpful single-line comment here

  sum = 0.01723 * readUltrasonicDistance(A0, A0);

  // find the distance

  Serial.println(sum);

  if (frequency <= sum) {

    digitalWrite(7, HIGH);

    digitalWrite(8, LOW);

    digitalWrite(9, HIGH);

    digitalWrite(10, LOW);

  } else {

    digitalWrite(7, LOW);

    digitalWrite(8, LOW);

    digitalWrite(9, LOW);

    digitalWrite(10, LOW);

  }

  delay(1000); // Wait for 1000 millisecond(s)

  // Servo motor starts

  for (counter = 0; counter < 10; ++counter) {

    for (i = 0; i <= 180; i += 1) {

      servo_11.write(i);

      delay(1); // Wait for 1 millisecond(s)

    }

    for (k = 1; k <= 10; k += 1) {

      servo_11.write(i);

      delay(10); // Wait for 10 millisecond(s)

    }

  }

  // color sensor detects

  int sum = 0;

  // amount of money

  int wavelenght = 0;

  for (counter2 = 0; counter2 < 10; ++counter2) {

    if (wavelenght >= 625 && wavelenght <= 740) {

      analogWrite(3, 255);

      analogWrite(5, 102);

      analogWrite(6, 102);

      sum = (sum + 20);

    }

    else if (wavelenght >= 565 && wavelenght < 590) {

      analogWrite(3, 255);

      analogWrite(5, 204);

      analogWrite(6, 51);

      sum = (sum + 200);

    }

    else if (wavelenght >= 500 && wavelenght <= 520) {

      analogWrite(3, 51);

      analogWrite(5, 255);

      analogWrite(6, 255);

      sum = (sum + 50);
    }

    else if (wavelenght >= 590 && wavelenght <= 625) {

      analogWrite(3, 255);

      analogWrite(5, 153);

      analogWrite(6, 255);

      sum = (sum + 2000);

    }

    if (wavelenght >= 385 && wavelenght <= 435) {

      analogWrite(3, 204);

      analogWrite(5, 51);

      analogWrite(6, 204);

      sum = (sum + 100);
    }

  }

  Serial.println("Amount is ");

  Serial.println(sum);

}

## Simulation

https://www.tinkercad.com/things/78pZpLrOda3-mighty-jofo/editel?sharecode=upftY9bvVPZFc-ULDBx2l60YHmO9iwstKMxzRysBKPw

[Viedo of working](https://github.com/Q-Division-2019-2020-Even/Team-3/blob/master/92ab3ef6-7bdc-4bda-a762-3954dd7e6cdf.webm)