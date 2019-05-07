
## Subsystem Name
   Input and activation unit
## Fabrication Unit
  foam sheet is used to place buttons,fabricated with card sheet.
## Interaction Aspect Details
   After coin detection,input is to be given through push button,accordingly,the input data is received and processed further and buzzer sound indicates activation of game .
## Program

void start(){

    lcd.clear();

    lcd.setCursor(0,0);

    lcd.print("Select level");

      

     
     while(1)  {

      if(digitalRead(easybut)==HIGH)


       {

        lcd.clear();

        digitalWrite(buzz,HIGH);

        delay(1000);

        digitalWrite(buzz,LOW);

        digitalWrite(greenled,HIGH);

        easy();

        digitalWrite(redled,HIGH); 

        digitalWrite(greenled,LOW);

        delay(3000);

        digitalWrite(redled,LOW);

        terminate();

        return;   

       }

       if(digitalRead(mediumbut)==HIGH)

       {

        lcd.clear();

        digitalWrite(buzz,HIGH);

        delay(1000);

        digitalWrite(buzz,LOW);

        digitalWrite(greenled,HIGH);

        medium();

        

        digitalWrite(redled,HIGH);

        digitalWrite(greenled,LOW);

        delay(3000);

        digitalWrite(redled,LOW);

        terminate();    

        return;

       }

       if(digitalRead(hardbut)==HIGH)

       {

        lcd.clear();

        digitalWrite(buzz,HIGH);

        delay(1000);

        digitalWrite(buzz,LOW);

        digitalWrite(greenled,HIGH);

        hard();

        digitalWrite(redled,HIGH);

        digitalWrite(greenled,LOW);

        delay(3000);

        digitalWrite(redled,LOW);

        terminate();    

        return;

       }

    }

 }


   
 ## Image

![Screenshot (100)](https://user-images.githubusercontent.com/47111298/57312263-d180c680-710a-11e9-9efc-95255d77f130.png)
 
   