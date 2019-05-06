### Subsystem Name

### **Input Unit**

### Fabrication Unit

 Card sheet is used to make this subsystem.

### Interaction Aspect Details

The subsystem is made according to the idea that when the coin is entered,the IR sensor is just above to detect the coin.
Here the 3 pins of IR sensor(VCC,Output,GND) are directly connected to arduino.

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