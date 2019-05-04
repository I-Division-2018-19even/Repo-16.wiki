## Program for Our Project

//LINEAR 8, 9
//Rotation 6, 7
#include <Servo.h>

Servo myservo;
void design1();
void stop_();
void design2();
int i_1 = 0;
  
void setup() {
  
  pinMode(6,OUTPUT);//rotation
  pinMode(7,OUTPUT);//rotation
 
  pinMode(8,OUTPUT);//linear
  pinMode(9,OUTPUT);//linear
  myservo.attach(11);
  
  Serial.begin (9600);
  myservo.write(0);
  delay(500);
  digitalWrite(6,LOW);
  digitalWrite(7,LOW);
  digitalWrite(8,LOW);
  digitalWrite(9,LOW);

}

void loop() {

int j = 0;
  //Design 1
  /*for(j = 0; j < 4; j++)
  {
    design1();
  }

  reset_1();
  stop_();*/

  //Design 2
  /*myservo.write(0);
  delay(500);
  design2();
  reset_2();
  exit(0);*/

  //DESIGN 3
  myservo.write(0);
  delay(500);
  design3();
  reset_3();
  exit(0);
}

void design1()
{
  
  digitalWrite(8,LOW);
  digitalWrite(9,HIGH);
  delay(1000);
  i_1++;
  digitalWrite(8,LOW);
  digitalWrite(9,LOW);
  delay(100);
  myservo.write(45);              // tell servo to go to position in variable 'pos'
    delay(1000);  
  digitalWrite(6,LOW);
  digitalWrite(7,HIGH);
  delay(17300);
  digitalWrite(6,LOW);
  digitalWrite(7,LOW);
  myservo.write(0);              // tell servo to go to position in variable 'pos'
    delay(1000);
  
}

void reset_1()
{
  myservo.write(0);              // tell servo to go to position in variable 'pos'
    delay(1000);
  digitalWrite(8,HIGH);
  digitalWrite(9,LOW);
  delay(i_1*1000);
  i_1 = 0;
  
}

void design2()
{  
  int j = 0;
  digitalWrite(8, HIGH);
  digitalWrite(9, LOW);
  delay(1000);
  digitalWrite(8, LOW);
  digitalWrite(9, LOW);
  delay(50);
  myservo.write(45);              // tell servo to go to position in variable 'pos'
    delay(1000);
  for(j = 0; j < 8; j++)
  {
    digitalWrite(6, HIGH);
    digitalWrite(7, LOW);
    delay(540);
    digitalWrite(6, LOW);
    digitalWrite(7, LOW);
    delay(10);
    digitalWrite(8, HIGH);
    digitalWrite(9, LOW);
    delay(1000);
    digitalWrite(8, LOW);
    digitalWrite(9, LOW);
    delay(10);
    digitalWrite(6, HIGH);
    digitalWrite(7, LOW);
    delay(1082);
    digitalWrite(6, LOW);
    digitalWrite(7, LOW);
    delay(10);
    digitalWrite(8, LOW);
    digitalWrite(9, HIGH);
    delay(1000);
    digitalWrite(8, LOW);
    digitalWrite(9, LOW);
    delay(10);
    digitalWrite(6, HIGH);
    digitalWrite(7, LOW);
    delay(540);
  }
  
 myservo.write(0);              // tell servo to go to position in variable 'pos'
    delay(1000);   
}

void reset_2()
{
  myservo.write(0);              // tell servo to go to position in variable 'pos'
    delay(1000);
  digitalWrite(6,LOW);
  digitalWrite(7,LOW); 
  digitalWrite(8,LOW);
  digitalWrite(9,HIGH);
  delay(1000);
  digitalWrite(8,LOW);
  digitalWrite(9,LOW);
}
void stop_()
{
  digitalWrite(6,LOW);
  digitalWrite(7,LOW);
  digitalWrite(8,LOW);
  digitalWrite(9,LOW);
  delay(5000);
}

void design3()
{
  digitalWrite(8,HIGH);
  digitalWrite(9,LOW);
  delay(1000);
  digitalWrite(8,LOW);
  digitalWrite(9,LOW);
  myservo.write(45);              // tell servo to go to position in variable 'pos'
    delay(1000);
  digitalWrite(6,LOW);
  digitalWrite(7,HIGH);
  delay(17300);
  digitalWrite(6, LOW);
  digitalWrite(7, LOW);
  myservo.write(0);              // tell servo to go to position in variable 'pos'
    delay(1000);
    
  for(int i = 0; i < 5; i++)
  {
    myservo.write(45);              // tell servo to go to position in variable 'pos'
    delay(1000);
    
  digitalWrite(8,HIGH);
  digitalWrite(9,LOW);
  delay(1000);
  digitalWrite(8, LOW);
  digitalWrite(9, HIGH);
  delay(1000);
  digitalWrite(8, LOW);
  digitalWrite(9, LOW);
  myservo.write(0);              // tell servo to go to position in variable 'pos'
    delay(1000);
    
  digitalWrite(6,LOW);
  digitalWrite(7,HIGH);
  delay(1154);
  digitalWrite(6,LOW);
  digitalWrite(7,LOW);

  myservo.write(45);              // tell servo to go to position in variable 'pos'
    delay(1000);
    
  digitalWrite(8,HIGH);
  digitalWrite(9,LOW);
  delay(500);
  digitalWrite(8, LOW);
  digitalWrite(9, HIGH);
  delay(500);
  digitalWrite(8, LOW);
  digitalWrite(9, LOW);
  myservo.write(0);              // tell servo to go to position in variable 'pos'
    delay(1000);
  digitalWrite(6,LOW);
  digitalWrite(7,HIGH);
  delay(1153);
  digitalWrite(6,LOW);
  digitalWrite(7,LOW);

  myservo.write(45);              // tell servo to go to position in variable 'pos'
    delay(1000);
    
  digitalWrite(8,HIGH);
  digitalWrite(9,LOW);
  delay(1500);
  digitalWrite(8, LOW);
  digitalWrite(9, HIGH);
  delay(1500);
  digitalWrite(8, LOW);
  digitalWrite(9, LOW);
  myservo.write(0);              // tell servo to go to position in variable 'pos'
    delay(1000);
  digitalWrite(6,LOW);
  digitalWrite(7,HIGH);
  delay(1153);
  digitalWrite(6,LOW);
  digitalWrite(7,LOW);
    
  }
}

void reset_3()
{
  myservo.write(0);              // tell servo to go to position in variable 'pos'
    delay(1000);
  digitalWrite(6,LOW);
  digitalWrite(7,LOW); 
  digitalWrite(8,LOW);
  digitalWrite(9,HIGH);
  delay(1000);
  digitalWrite(8,LOW);
  digitalWrite(9,LOW);
}
