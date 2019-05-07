### Subsystem Name

  Input Unit

### Fabrication Unit

 Card sheet is used to make this subsystem.

### Interaction Aspect Details

The subsystem is made according to the idea that when the coin is entered,the IR sensor is just above to detect the coin.
There is data interaction when the coin is detected and the message is transferred to subsystem 2 to activate the game.

### Program

void setup() {
  
  pinMode(7,INPUT);

}

void loop() {
  
  int IR_state=digitalRead(7);

  if(IR_state == LOW)
{

          start();
}
 
### Image

![Input unit](https://user-images.githubusercontent.com/47136873/57294098-307f1500-70e4-11e9-8bfa-768dc7218696.jpg)


