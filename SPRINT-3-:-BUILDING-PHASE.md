# Sprint 3 :BUILDING PHASE:-

## Subsystem name 
Processing Unit.

## Fabrication Plan  
Fabricated using card sheets.The connections are hidden through a cabinet in the back.

## Interaction Aspect Details 

Servos are attached to the back side of the face. The targets are attached to the servos' arm. LDR sensors are attached to the targets right in the middle and they are connected to Arduino through breadboard. This subsystem involves data interaction since the signals are sent from other subsystems as easy, medium or hard respectively. Also the data interaction between sprint 3 and 4 is present since the score is passed to sprint 4.

## Program

#include<Servo.h>
Servo s1,s2,s3,s4;

int i=0,pos=0;

int ld1=44;

int ld2=11;

int ld3=23;

int ld4=46;

int score=0;

int interval=180000;

void setup() {

  Serial.begin(9600);


  s1.attach(5);

  s2.attach(3);

  s3.attach(4);

  s4.attach(2);

  delay(1000);

  pinMode(ld1,INPUT);

  pinMode(ld2,INPUT);

  pinMode(ld4,INPUT);

  pinMode(ld3,INPUT);

  // put your setup code here, to run once:



}





void cal1()

{

  


  long int time_ref=millis();


  while(millis()-time_ref<1000)

  {

    int ldr1=digitalRead(ld1);

    int ldr2=digitalRead(ld2);


    int ldr3=digitalRead(ld3);
    int ldr4=digitalRead(ld4);

    if(ldr1 == LOW || ldr2==LO
W || ldr3==LOW || ldr4==LOW)

    {   

      i++;

      delay(500);


    }
  }

}




void cal2()


{
  
  long int time_ref=millis();

  while(millis()-time_ref<800)

  {

    int ldr1=digitalRead(ld1);

    int ldr2=digitalRead(ld2);

    int ldr3=digitalRead(ld3);

    int ldr4=digitalRead(ld4);

    if(ldr1 == LOW || ldr2==LOW || ldr3==LOW || ldr4==LOW)

    {   

      i++;

      delay(500);

    }

  }

}


void cal3()

{
  
  long int time_ref=millis();

  while(millis()-time_ref<500)

  {

    int ldr1=digitalRead(ld1);

    int ldr2=digitalRead(ld2);

    int ldr3=digitalRead(ld3);

    int ldr4=digitalRead(ld4);

    if(ldr1 == LOW || ldr2==LOW || ldr3==LOW || ldr4==LOW)

    {   

      i++;

      delay(500);

    }

  }

}


 void easy()

 {

   long int time_ref=millis();

    s1.write(0);

    s2.write(0);

    s3.write(0);

    s4.write(0);

  while(millis()-time_ref<interval)

  {

    long randomNumber;


  randomNumber=random(2,6);

  if(randomNumber== 2)

  {
    opeasy(s4);


  }

  else if(randomNumber== 3)

  {

    opeasy(s2);

  }

  else if(randomNumber== 4)

  {

    opeasy(s3);

  }

  else if(randomNumber== 5)

  {

    opeasy(s1);

  }

  }

  
 }



 void opeasy(Servo sx)

 {

  int ldr1=digitalRead(ld1);

  int ldr2=digitalRead(ld2);

  int ldr3=digitalRead(ld3);

  int ldr4=digitalRead(ld4);

  for(pos=0;pos<=100;pos+=5)

  {

      sx.write(pos);

      delay(15);

  }

   cal1();

  for(pos=100;pos>=0;pos-=5)

  {

    sx.write(pos);

    delay(15);

  }

 }


  void medium()

 {

   long int time_ref=millis();

    s1.write(0);

    s2.write(0);

    s3.write(0);

    s4.write(0);

  while(millis()-time_ref<interval)

  {

         long randomNumber;

    
      randomNumber=random(2,6);

      if(randomNumber== 2)

      {

        opmedium(s4);

      }

      else if(randomNumber== 3)

      {

        opmedium(s2);

      }

      else if(randomNumber== 4)

      {

        opmedium(s3);

      }

      else if(randomNumber== 5)

      {

        opmedium(s1);

      }

  }

  
 }

 void opmedium(Servo sx)

 {

  for(pos=0;pos<=100;pos+=5)

  {

    sx.write(pos);

    delay(15);

  }

    cal2();

  for(pos=100;pos>=0;pos-=5)

  {

    sx.write(pos);

    delay(15);

  }

}


void hard()

 {

  long int time_ref=millis();

    s1.write(0);

    s2.write(0);

    s3.write(0);

    s4.write(0);

  while(millis()-time_ref<interval)

  {
          long randomNumber;
    
      randomNumber=random(2,6);


      if(randomNumber== 2)

      {

        ophard(s4);

      }

      else if(randomNumber== 3)

      {

        ophard(s2);

      }

      else if(randomNumber== 4)

      {

        ophard(s3);

      }

      else if(randomNumber== 5)

      {

        ophard(s1);

      }

  }

  
 }

 void ophard(Servo sx)

 {

  for(pos=0;pos<=100;pos+=5)

  {

    sx.write(pos);

    delay(15);

  }

   cal3();

  for(pos=100;pos>=0;pos-=5)

  {

    sx.write(pos);

    delay(15);

  }

 }

## Image
![IMG_20190503_143750](https://user-images.githubusercontent.com/47136873/57294241-a1263180-70e4-11e9-8c25-12151e2b42f2.jpg)

