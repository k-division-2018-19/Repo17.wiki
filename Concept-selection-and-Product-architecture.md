## Prioritized objectives 

1.Safety

2.User friendly

3.Portability

4.single player

## weightage for the objectives :
|Objectives|Weightage|
|:---------|:--------|
|Safety|9 |
|User friendly|7 |
|Portability| 6|
|single player|5 | 


## PUGH Chart

|Objective| Weightage |Design idea 1| Design idea 2| Design idea 3| Design idea 4|
|:--------|:----------|:------------|:-------------|:-------------|:-------------|
|Safety| 9|++|+ |datum |0|
|User friendly|7 | 0|0 |datum |-|
|Portability| 6|+ |+ |datum |-|
|single player|5 | +| -|datum |-|
|Score (+) | |29|15|0|0|
|Score (-) | |0|-5|0|-18|
|Total| |29|10|0|-18|

The concept selected through PUGH chart is design 1.
## Design 1
![s3](https://user-images.githubusercontent.com/47136873/53227998-e4f0c980-36a5-11e9-934e-f324f6bf1755.jpeg)

## JUSTIFICATION OF PUGH CHART

|Design idea no.|Objective|Score given|Justification|
|:--------------|:--------|:----------|:------------|
|1| Safety |18|It is safe because it uses laser light to hit the object and no physical components which may harm the user.|
| |User friendly|0|Since it is as easy to use as datum.|
| |Portability|6|The components used in this design are lighter than that of datum.|
| | single player|5|Two people can play this game easily.|
|2|Safety|9|It is safer than the datum as touch sensors are used in design 2 while the datum uses regulator switch.|
| | User friendly|0| Since it is as easy to use as datum.|
| |Portability|6| The components used in this design are lighter than that of datum.|
| |Multiplayer|-5|Slightly inconvenient for 2 people to play.|
|3|Safety|datum|-|
| | User friendly|datum|-|
| |Portability|datum|-|
| |Multiplayer|datum|-|
|4|Safety|0|Since it is as safe as the datum the score is assigned as 0|
| | User friendly|-7|It is not as easy to handle as datum|
| | Portability|-6|The components used are slightly heavy compared to datum |
| |Multiplayer|-5| Slightly inconvenient for 2 people to play.|

## Function tree

![screenshot 34](https://user-images.githubusercontent.com/47111298/53787689-b2688b80-3f45-11e9-956e-1601723aa45f.png)

## Functions and Sub-Function

|Function|SubFunction|
|:-------|:----------|
|1.Activation of the game|Ask user to enter the coin|
| |Indication of coin entered|
| |Activate game through beep sound|
|2.Interaction with players|Actuate the game by indicating green led light.|
| | Start the timer when the game is actuated|
| | Indicate termination of game through red led light.|
|3. Setting difficulty level|Ask user to select difficulty as easy, medium, hard.|
|4.Displaying result| Calculate and display the score|
| |Display winner for new high score|

## Clustering the system

![Subsystems chart](https://user-images.githubusercontent.com/47136873/54214856-fbec4400-450c-11e9-9dd9-2c39e489a6da.png)

## Subsystem identified:
1.	Input unit
2.	Activation unit.
3.	Processing unit.
4.	Displaying unit.

 ## Subsystem interaction detail

#### 1.Input unit.

|  |Activation unit| Processing unit |Displaying unit|
|:-|:--------------|:----------------|:--------------|
|Material interaction|0|0|0|
|Energy interaction|0|0|0|
|Data interaction|1|0|0|
|Spatial interaction|0|0|0|

When the coin is entered the Input unit sends signal to activation unit to activate the game.



#### 2. Activation unit

|  |Input unit | Processing unit |Displaying unit|
|:-|:----------|:----------------|:--------------|
|Material interaction|0|0|0|
|Energy interaction|0|0|0|
|Data interaction|1|1|0|
|Spatial interaction|0|0|0|

Activation unit receives signal(data) from input unit to activate the game. Then activation unit will set game difficulty level then it will pass further control to processing unit.


#### 3. Processing unit

|  |Input unit| Activation unit |Displaying unit|
|:-|:---------|:----------------|:--------------|
|Material interaction|0|0|0|
|Energy interaction|0|0|0|
|Data interaction|0|1|1|
|Spatial interaction|0|0|0|

Processing unit will receive game difficulty level (data) from activation unit so that it can actuate the game by giving signals through led light, start the timer and then give indication of termination of game through led light(signal).


#### 4. Displaying unit 

|  | Input unit |Activation unit| Processing unit | 
|:-|:-----------|:--------------|:----------------|
|Material interaction|0|0|0|
|Energy interaction|0|0|0|
|Data interaction|0|0|1|
|Spatial interaction|0|0|0|

Displaying unit will receive game termination signal(data) from processing unit so that it can compute the score and display players score on scoreboard. 




