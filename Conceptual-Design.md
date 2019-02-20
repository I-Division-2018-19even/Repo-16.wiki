## Problem Definition 
A boy in an upcoming Rangoli competition wants to show his talent of creating Rangoli with a robot. The machine should make accurate rangoli and work automatically. The machine should be user-friendly and cost-effective. The cost of the prototype should not exceed 4000 rupees, be portable and should print rangoli of size 3x3 (feet) with least two colors. The weight of the machine should not exceed 3Kg.The bot works only on Battery. The machine should take the input from the _user. _The user will give the desired design he/she wants. The machine will analyze the input and design given by the user and will give the desired output using software installed in it. The machine should be mobile for drawing the rangoli and retrieving rangoli from storage. It should give the user the option of selecting the color. The machine has to give an indication when the process is complete or rangoli is not available. The bot will erase the rangoli on command. The machine can detect the progress of rangoli.

 ## Black Box
![black box](https://user-images.githubusercontent.com/46928276/52684509-7bb5db80-2f6c-11e9-9644-ba182017a071.png)

 ## List of main Functions
1.User Interaction.  
2.The motion of the machine.  
3.Storage and disposal of rangoli.    


## User Interaction Table
|User Interactions|System Behavior|
|-----------------|---------------|
|Stores rangoli|Storage|
|Switching on|Gets started|
|             |If the color is not available gives indication|
|Shows design|Reads the design|
|              |Analyses the given design|
|Selects color|Checks for availability of  color|
|             |If the color is available proceeds further|
|             |Retrieves the respective color from Storage|
|             |Gets into motion according to the design given|
|             |Completes the given design by disposing the rangoli on tile/floor|
|             |Completes the design|
|             |Gives the indication after completion|
|Checks the rangoli|                     |
|press erase button if he/she wanted to|Senses the rangoli |
|                                      |erases the rangoli in a schematic way |

## Functional Tree
![main](https://user-images.githubusercontent.com/46928276/52685079-6e99ec00-2f6e-11e9-95a7-01eb31af2fc7.png)

## Glass box

![glass box](https://user-images.githubusercontent.com/44310129/52685410-9e95bf00-2f6f-11e9-8279-e93ed455d0c1.JPG)



## Morphological chart

|Functions|Model 1|Model 2|Model 3|Model 4|
|----------|-------|-------|--------|-------|
|Energy supply|By battery|Through Electricity|Solar power|Solar|
|Mode of input|Touch panel|Drawing|Read and analyse|read and analyse|
|Storage|Water Bottle|Cylinder|Cylinder|Box| 
|Indication |LED|Buzzer|Digital Output|LED|
|Motion|Wheels|Fan|Ball|Wheel|
|Disposal of Rangoli|Bottle|Funnel|Mesh|Drawing Pen|
|Pen movement|Step wise|X-Y plane|step wise|Uniform|
|Starting of machine|Switch|Remote|Sensor|Remote|
|Control|CNC|Remote|Automatic|Automatic|

![](https://user-images.githubusercontent.com/46928298/52945205-3263f280-3397-11e9-86c4-65a1689cdcd4.jpg)

![](https://user-images.githubusercontent.com/46928298/52945858-b8346d80-3398-11e9-9f80-65570535a5bc.jpg)

![](![pic](https://user-images.githubusercontent.com/46928276/52942497-21b07e00-3391-11e9-85ff-ad74c91dae16.png))

![](https://user-images.githubusercontent.com/42804008/53066702-15463580-34f7-11e9-9c41-3114a43e368d.jpg)

![](https://user-images.githubusercontent.com/46928276/52942497-21b07e00-3391-11e9-85ff-ad74c91dae16.png)

