# SPRINT 4: DISPLAYING UNIT
## FABRICATION PLAN
   
   We have used LCD 16x2 display for the displaying unit.

## INTERACTION ASPECT DETAILS

   This subsystem contains data interaction with subsystem 3, since the score has to be displayed and the connections are made accordingly through breadboard to Arduino. Also it indicates the termination of the game.

## PROGRAM
   
#include<LiquidCrystal.h>

const int rs = 28, en = 27, d4 = 26, d5 = 25, d6 = 24, d7 = 42;

LiquidCrystal lcd(rs, en, d4, d5, d6, d7);

void setup() {

  Serial.begin(9600);

  // set up the LCD's number of columns and rows:

  lcd.begin(16, 2);
}

 void terminate(){

    lcd.print("Game Over!");

    lcd.setCursor(0,1);

    lcd.print("score:");

    lcd.setCursor(6,1);

    lcd.print(score);

    delay(5000);

    lcd.noDisplay();
}

## IMAGE

![IMG_20190506_122114](https://user-images.githubusercontent.com/47136873/57294315-da5ea180-70e4-11e9-8dea-7b604ac2af6f.jpg)


