# GAME MACHINE

## Introduction
### The nature the games sparked competition among players, who could record their high scores … and were determined to mark their space at the top of the list.

The first recognized example of a game machine was unveiled by Dr. Edward Uhler Condon at the New York World’s Fair in 1940. The game, based on the ancient mathematical game of Nim, was played by about 50,000 people during the six months it was on display, with the computer reportedly winning more than 90 percent of the games.

However, the first game system designed for commercial home use did not emerge until nearly three decades later, when Ralph Baer and his team released his prototype, the “Brown Box,” in 1967.

## Gaming machine.
Gaming machines were being introduced in the man kind mainly for entertaining purpose  . The different types of gaming machines proved to be very helpful in making them stress free and healthy in their regular busy mode of life. There were many mental and physical efforts in establishing and developing the games which serve many purposes to make someone very active.
 
## Sources Of Information

### Youtube:
#### An Introduction to the Arduino
https://www.youtube.com/watch?v=CqrQmQqpHXc

![](https://qph.fs.quoracdn.net/main-qimg-f388bbc7a3c848f45be39b4c6255e2ec.webp)
Figure-About Arduino

### Wikipedia
#### Arduino is an open-source hardware and software company, project and user community that designs and manufactures single-board microcontrollers and microcontroller kits for building digital devices and interactive objects that can sense and control both physically and digitally.

### Instructables
#### ARDUINO CLASS
https://www.instructables.com/class/Arduino-Class/

![](https://user-images.githubusercontent.com/47111298/52456916-49c40400-2b7d-11e9-9961-d175910a0296.PNG)

### Books
#### Beginning Arduino (Technology in Action)

Using clear, easy-to-follow examples, Beginning Arduino (Technology in Action) reveals the software side of Arduino and explains how to write well-crafted sketches using the modified C language of Arduino. No prior programming experience is required! The downloadable sample programs featured in the book can be used as-is or modified to suit your purpose 

![](https://images-na.ssl-images-amazon.com/images/I/51ebnq9HmxL._SX403_BO1,204,203,200_.jpg)

#### Arduino Project Handbook: 25 Practical Projects to Get You Started
Arduino Project Handbook is a beginner-friendly collection of electronics projects using the low-cost Arduino board. With just a handful of components, an Arduino, and a computer, you’ll learn to build and program everything from light shows to arcade games to an ultrasonic security system.

![](https://images-eu.ssl-images-amazon.com/images/I/51rHS1opBPL.jpg)

### Tutorials
Tutorials on arduino @Arduino_Project_Hub
![](http://blog.arduino.cc/wp-content/uploads/2013/07/Arduino_logo_pantone.png)
https://www.arduino.cc/en/Tutorial/HomePage?from=Main.Tutorials

## Game machines examples
1.Arduino rock paper scissor game
https://youtu.be/dyqY6foVHlk

2.Chess robot
https://youtu.be/NefiXZ7BCsE

3.shooting game
https://youtu.be/hSp-GUl2C6k

4.A little arduino arcade game
https://youtu.be/hSp-GUl2C6k

5.Arduino shooting gun
https://www.youtube.com/watch?v=-eAol3mhZas

6.Reaction time game
https://www.youtube.com/watch?v=R8cpxXmxgs0

7.Arduino ping pong game
https://www.youtube.com/watch?v=R8cpxXmxgs0

8.Mobile retro game
https://youtu.be/0Sk8tsyRRcU

9.Game board
https://youtu.be/iWmxBmxxAc4

10.Gaming emulator
https://www.instructables.com/id/Gaming-Emulator/


## Some Existing Solutions

There are certain examples of some gaming machines listed below:
  

## 1. Arduino Controlled Pinball Machine:
Arduino Controlled Pinball Machine

Building an Arduino controlled pinball machine required a combination of woodworking, mechanical, electronic and programming skills. It took about six months of part time effort to create and was the most complicated thing I’ve ever built. This is mainly because I was unable to find much information on how to build a pinball machine.

This document will provide a description of how this machine was built. I will try to provide enough references so that if you decide to build your own, you should have an easier time of it than I did. At the same time, I cannot stress enough the need to test everything. I used a spare piece plywood to prototype every component before installing in the actual machine. This will save you a lot of grief in the long run.


![](https://hackster.imgix.net/uploads/cover_image/file/111515/DSCN0391.JPG?auto=compress%2Cformat&w=900&h=675&fit=min)
 
 |SL. No| COMPONENTS USED | MECHANISMS	| LINKS |
 |-------|-----------------|-------------|-------|
 | a     |Electrical   | ||
 |1.     |Arduino|It determines when switches are activated, it turns lights on or off accordingly, it keeps track of scoring.|      https://www.youtube.com/watch?v=EELLFGi0vMk|
 |2.|24V Power Supply | To run the gaming machine |https://www.circuitspecialists.com/ps1-150w-24.html|
 |3.|LED sensors|sensing hit by the ball|https://wiki.analog.com/university/courses/electronics/electronics-lab-led-sensor|
|b   |mechanical | ||
|1.|case|mechanical support for the system|javascript:openLightBox('bD10', 0);|
|2.|Ball Shooter or Plunger|shoots the pinball|http://www.marcospecialties.com/pinball-parts/B-12445|

 ## 2. Wooden Chess Board with Piece Recognition
This site describes a fully working chess computer that recognises piece positions using reed switches and signals its move using a LED on each square. https://www.youtube.com/watch?v=f4WUa8H0cPo,It runs from an Arduino which controls the board, connected to a Raspberry PI which runs the chess engine Stockfish and a chess rules library called Chessboard. It is completely self contained, just plug it in, press the green button and you are playing.![](https://hackster.imgix.net/uploads/cover_image/file/107575/Chess%20Computer.JPG?auto=compress%2Cformat&w=900&h=675&fit=min)
 
|SL. No | COMPONENTS USED | MECHANISMS	| LINKS |
|-------|-----------------|-------------|-------|
| a|Electrical   | ||
|1.|Raspberry Pi Model B+ Board -  RASPBERRY-MODB+-512|runs the chess engine Stockfish and a chess rules library called Chessboard. |https://cpc.farnell.com/raspberry-pi/raspberry-modb-512/raspberry-pi-board-model-b-512mb/dp/SC13456?CMP=EU-Avnet-PLP-cross-sell|
|2.|Arduino Uno Rev 3|controlls board|https://store-cdn.arduino.cc/usa/catalog/product/cache/1/image/520x330/604a3538c15e081937dbfbd20aa60aad/a/0/a000066_featured_4.jpg|
|3.|LCD display|It displays levels and options|https://whatis.techtarget.com/definition/LCD-liquid-crystal-display|
|b.|mechanical| ||
|1.|wooden board|mechanical support|https://www.google.com/search?q=wooden+chess+board&rlz=1C1CHBF_enIN814IN814&source=lnms&tbm=isch&sa=X&ved=0ahUKEwjLwrXQhqrgAhVDPHAKHUWxD_YQ_AUIDigB&biw=1494&bih=742#|
## 3.Simulator car
Car racing is not possible nowadays in heavy traffic.so to provide same experience ,it gives the natural feel,because it has got all the driving components that racing car has,the gaming world has given the gamers 'the simulator car'.it is perfect blend of elecronic and mechanical components.


![](https://t2.ftcdn.net/jpg/02/38/61/29/400_F_238612921_isC1z45RPi45DwsYIARDXHbbjkrLXIK6.jpg)



|SL. No | COMPONENTS USED | MECHANISMS	| LINKS |
|-------|-----------------|-------------|-------|
| a|Electrical   | ||
|1.|piezo sensors|it senses the presssure allows current accordingly|http://www.airmartechnology.com/?gclid=EAIaIQobChMIvu3NzZKq4AIVVCUrCh2P7wYkEAMYASAAEgJBdPD_BwE|
|2.|LED screen|displays the virtual racing|https://cdn.mos.cms.futurecdn.net/b5NjmopyQRnnpiNQp4X3tR-970-80.jpg|
| b.|mechanical| ||
|1.| springs|temprorily stores potential energy|https://www.meineke.com/blog/types-of-springs-for-your-vehicle/|
|2.| gears| transfer energy|https://www.google.com/imgres?imgurl=https://basic2tech.files.wordpress.com/2015/12/gears2a.png&imgrefurl=https://basic2tech.wordpress.com/2015/12/17/gears/&h=915&w=1024&tbnid=XbHYHTRsxud2JM:&q=gears&tbnh=178&tbnw=200&usg=AI4_-kQXdpJ0wAi5gjeNPsw-V8HXHr2Qsw&vet=1&docid=NOchU2-UO4xArM&itg=1&sa=X&ved=2ahUKEwiz4J6DmKrgAhXJpY8KHeYPA44Q_B0wI3oECAIQBg|
|3.|s## teering|judges the direction of wheel|https://www.google.com/imgres?imgurl=https://www.carpowergrid.com/media/catalog/product/s/p/sparco_p270_leather_steering_wheel_india.jpg&imgrefurl=https://www.carpowergrid.com/sparco-p270-steering-wheel-leather-black/&h=1200&w=1200&tbnid=uMxlGcS0T35XHM:&q=steering&tbnh=186&tbnw=186&usg=AI4_-kRDR55ukUCr1QfbnG5DZ0IyCrlq7Q&vet=1&docid=SSdbIxUeyW3PdM&itg=1&sa=X&ved=2ahUKEwjUr6SjmKrgAhXLinAKHVHKBckQ_B0wH3oECAEQBg|

## 4.Slot machine
A slot machine , known variously as a fruit machine , puggy ,the slots (Canadian and American English), poker machine/pokies.The classic mechanical designs have been almost completely replaced by computer-controlled machines. But the game has remained the same. The player pulls a handle to rotate a series of reels (typically three) that have pictures printed on them. Winning or losing is determined by which pictures line up with the pay line, a line in the middle of a viewing window. If each reel shows the same winning picture along the pay line, you win (certain single images are sometimes winners as well). The amount you win -- the payout -- depends on which pictures land along the pay line.

![](https://upload.wikimedia.org/wikipedia/commons/thumb/8/82/Las_Vegas_slot_machines.jpg/300px-Las_Vegas_slot_machines.jpg)

|SL. No | COMPONENTS USED | MECHANISMS	| LINKS |
|-------|-----------------|-------------|-------|
| a|Electrical   | ||
|1.|computerization|coding has been done|https://en.wikipedia.org/wiki/Slot_machine#Computerization|
|b.|mechanical| ||
|1.|springs and bearings|tranfers energy and bearings reduce friction while rolling|https://www.meineke.com/blog/types-of-springs-for-your-vehicle/|
|2.|lever|to trigger the mechanical functions|http://cdn.shopify.com/s/files/1/2046/8557/products/Yellow-Octopus-Coin-Operated-Slot-Machine-Pokie-Money-Box_1024x1024.jpg?v=1533717177|

## Working principle of Common components needed for the design:

1. Connecting wires=>
Depending upon the demands of the operations to be handled by the robot ,different types of connecting wires may be used.They are used to connect the different sections of the system.

![](https://www.exploringarduino.com/wp-content/uploads/2013/05/45040-dscn0624-400x300.jpg)

2. Power supply=> 
The robots need power to provide the voltage signals that make the motors turn, the sensors operate and the robot brain. The simplest way of doing so is to use batteries. ... Rechargeable batteries can be used to help this.
![](https://images-na.ssl-images-amazon.com/images/I/71ecltR6HdL._SX425_.jpg)

3. Arduino=>The Arduino Robot is the first official Arduino on wheels. The robot has two processors, one on each of its two boards. The Motor Board controls the motors, and the Control Board reads sensors and decides how to operate. Each of the boards is a full Arduino board programmable using the Arduino IDE

![](https://upload.wikimedia.org/wikipedia/commons/thumb/3/38/Arduino_Uno_-_R3.jpg/220px-Arduino_Uno_-_R3.jpg)

4. Motor Driver=> Motor drivers acts as an interface between the motors and the control circuits. Motor require high amount of current whereas the controller circuit works on low current signals. So the function of motor drivers is to take a low-current control signal and then turn it into a higher-current signal that can drive a motor.

![](https://www.robotshop.com/media/catalog/product/cache/image/380x380/9df78eab33525d08d6e5fb8d27136e95/2/a/2a-dc-motor-driver-arduino-shield_1.jpg)


5. Servo Motor=> A servomotor is a closed-loop servomechanism that uses position feedback to control its motion and final position. The input to its control is a signal (either analogue or digital) representing the position commanded for the output shaft. 

![](https://www.elprocus.com/wp-content/uploads/2017/01/DC-Motor-1.png)

6. IR sensor=> An infrared  sensor circuit is one of the basic and popular sensor module in an electronic device. This sensor is analogous to human’s visionary senses, which can be used to detect obstacles and it is one of the common applications in real time.This circuit comprises of the following components.

![](https://images-na.ssl-images-amazon.com/images/I/61gbfMxD%2BrL._SX342_.jpg)


## 

### Cost of the product will be between Rs 2000 and Rs 4000.


