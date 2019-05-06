# SPRINT 4: DISPLAYING UNIT
## FABRICATION PLAN
   
   We have used LCD 16x2 display for the displaying unit.

## INTERACTION ASPECT DETAILS

   First it will display a message "welcome please enter coin".Once user enters the coin then it display a message "select level" then after selecting the level i.e. game difficulty, game will start,then it will display the score of the player.Then when the game stop it will display a message "Game over" and total score of player.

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

## SUBSYSTEM PHOTO

