# List of objectives identified
1. Accuracy
2. Affordability
3. User friendly
4. Automatic
# Weights assigned to prioritized objectives
|Objectives|Weightage|
|----------|---------|
|Accuracy|9|
|Affordability|7|
|Automatic|6|
|User friendly|5|
# PUGH Chart
|Objectives|Weightage|Design idea 1|Design idea 2|Design idea 3|Design idea 4|
|----------|---------|-------------|-------------|-------------|-------------|
|Accuracy|9|++|Datum|-|+|
|Affordability|7|-|Datum|++|++|
|Automatic|6|+|Datum|+|++|
|User friendly|5|--|Datum|+|++|
|+ Score||24|0|25|45|
|- score||17|0|9|0|
|Total|27|7|0|16|45|

## DESIGN SELECTED
Design - 4  
![pic](https://user-images.githubusercontent.com/46928276/52942497-21b07e00-3391-11e9-85ff-ad74c91dae16.png)


# JUSTIFICATION
|Design no.|Objective|score|Justification|
|----------|---------|-----|-------------|
|1|Accuracy|18|As we are using stepper motors the movement is pre-defined and it draws accurate design|
||Affordability|-7|Expensive equipments are needed for it|
||Automatic|-6|Movement is fully automatic|
||User friendly|-10|It is complicated to input a design|
|3|Accuracy|-9|The movement is not very flexible to draw many designs|
||Affordabilty|21|As we are not using expensive devices in it|
||Automatic|6|It is fully automatic|
||User friendly|5|It is difficult to use it|
|4|Accurracy|9|As it is starionary and has 2 degrees of freedom it is quite accurate|
||Affordability|14|It will be stationary and the only 2 motors are used|
||Automatic|12|It is fully automatic|
||User friendly|10|It is easy to use|

# Identify subsystems
1. Input system
2. Storage system
3. Filling system
4. Notification system 


### sub system 1
| |sub system 2|sub system 3|sub system 4|
|-|------------|------------|------------|
|Energy interaction|1|1|1|
|Data interaction|1|1|1|
|Material interaction|0|0|0|
|spatial interaction|0|1|0|

### sub system 2
| |sub system 1|sub system 3|sub system 4|
|-|------------|------------|------------|
|Energy interaction|1|1|1|
|Data interaction|1|0|1|
|Material interaction|0|1|0|
|spatial interaction|0|0|0|

### sub system 3
| |sub system 1|sub system 2|sub system 4|
|-|------------|------------|------------|
|Energy interaction|1|1|1|
|Data interaction|1|0|0|
|Material interaction|0|1|0|
|spatial interaction|1|0|0|
 
### sub system 4
| |sub system 1|sub system 2|sub system 3|
|-|------------|------------|------------|
|Energy interaction|1|1|1|
|Data interaction|1|1|0|
|Material interaction|0|0|0|
|spatial interaction|0|0|0|

![](https://user-images.githubusercontent.com/42804008/52945459-c9c94580-3397-11e9-909e-2363b3a1f41a.JPG)
# GLASS BOX CLUSTERING  

![](https://user-images.githubusercontent.com/42804008/52931803-bc01c900-3373-11e9-9052-922bf07629ac.JPG)

## System Interaction Table 


# storage unit 
|User Interactions|System Behavior|
|-----------------|---------------|
|Stores rangoli|Storage|
|Switching on|Gets started|
|             |If the color is not available gives indication|
# Input unit
|User Interactions|System Behavior|
|-----------------|---------------|
|Shows design|Reads the design|
|              |Analyses the given design|
|Selects color|Checks for availability of  color|
|             |If the color is available proceeds further|
# Filling unit
|User Interactions|System Behavior|
|-----------------|---------------|
|             |Retrieves the respective color from Storage|
|             |Gets into motion according to the design given|
|             |Completes the given design by disposing the rangoli on tile/floor|
|             |Completes the design|
|             |Gives the indication after completion|
|Checks the rangoli|                     |
# Indication unit
|User Interactions|System Behavior|
|-----------------|---------------|
|             |Gives the indication if rangoli is not available|
|             |Gives the indication after completion|

## Functional tree Vs Components
|Functions|Components|
|----|-----|
|Energy input|Dc battery supply|
|User input |Mobile|
|Nozzle cap|servo motor|
|Movement of Nozzle|Stepper motor|
|Storage unit |Cylindrical funnel|
|Indication |LEDs & Sounds|
|Change colour|servo motor|
|Micro controller|Arduino mega 2560|