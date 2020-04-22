#include<Servo.h>

  Servo myservo;

  int pos=0;

void setup() {

  // put your setup code here, to run once:

   myservo.attach(11);

   pinMode(7,OUTPUT);

   pinMode(8,OUTPUT);

   pinMode(9,OUTPUT);

   pinMode(13,INPUT);

   pinMode(10,OUTPUT);

   Serial.begin(9600);
}


void loop() {

  // put your main code here, to run repeatedly:

  int sum=0;

  char ch,IR_sensor;

   if(IR_sensor==HIGH)

   {

      digitalWrite(7,HIGH);

      digitalWrite(8,LOW);

      digitalWrite(9,HIGH);

      digitalWrite(10,LOW);

   }

   else if(IR_sensor==LOW)

   {

      digitalWrite(7,LOW);

      digitalWrite(8,LOW);

      digitalWrite(9,LOW);

      digitalWrite(10,LOW);

   }

   //Sensor detects and roller rotates

   delay(100);

   for(pos=0;pos<=180;pos+=1)

     {

        myservo.write(pos);

        delay(10);

     }

   for(pos=180;pos>=0;pos-=1)

     {

        myservo.write(pos);

        delay(10);

     }

     //Servo motor rotates and pushes the notes into the storage

     while(IR_sensor==HIGH)

     {

      Serial.print("You have entered\n");

      Serial.println(ch);

      sum++;

     }

     Serial.print("Total amount is\n");

     Serial.println(sum);

     //Total amount is counted

}