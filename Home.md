# Lab 3 Report - Transistors as Switches *****Incomplete***

Group members:
* Anastasia Myers
* Lauren Shackleford
* Rebecca Stacy
>
Date: 2/1/2024

## Summary
The purpose of this lab is

### Objective: learn to use diodes, LEDS, and transistors in a basic current 

## Design and Methods

### Part 1 - LED Driving Circuits
#### Circuit 1 - An LED directly connected to a switch
This circuit was constructed on a breadboard. Measurements for voltage were taken at each labeled arrow,
 
![Lab3Cicuit1](https://github.com/laurshack/BAE305-SP24-Lab3/assets/130409872/a859f761-ee80-4d84-8a49-85f51a96f7fc)

![Lab3Circuit2](https://github.com/laurshack/BAE305-SP24-Lab3/assets/130409872/13466f73-3eea-4116-aa23-9d7e69acc851)

## Testing Description

## Discussion

## Results 

## Conclusion




Circuit 2 - LED driven by a transistor with a fixed current

Circuit 3 - Controlling LED current using a transistor

### Part 2 - Motor Driving Circuit
Circuit 4 - Turning motor on and off using a transistor

Circuit 5 - Controlling motor current and speed using a transistor

## Results

Real values of the resistors
| Resistor (nominal value) | Actual value (Ohm) |
|:------------------------:|:------------------:|
|   270                    |  269.4             |
|   1k                     |  987               |
|   2.2                    |  2.4               |

### Part 1 - LED Driving Circuits
Circuit 1
| Test Point | Voltage (Switch On) | Voltage (Switch Off) |
|:----------:|:-------------------:|:--------------------:|
|     T1     | 4.995V     | 4.995V   |          
|     T2     | 1.967V     | 4.994V   | 
|     T3     | 0.064V     | 3.7V     | 
|     T4     | 0.010 V    | 0V       | 
|            |                             |                |
|  **Component** | **Voltage Across (Switch On)** | **Voltage Across (Switch Off)** |
|     R1         |   3 .00V                       |   0V                            |          
|     LED1       |   1.86V                        |   0.056V                        | 
|     S1         |   0.017V                       |   3.703V                        | 
|                |                             |                |  
|       | **Current Through (Switch On)** | **Current Through (Switch Off)** |
|  LED1 |   11.25 mA                      |   0.01mA                         |

Circuit 2
| Test Point | Voltage (Switch On) | Voltage (Switch Off) |
|:----------:|:-------------------:|:--------------------:|
|     T1     | 4.996V     | 4.991V   |          
|     T2     | 1.924V     | 4.990V   | 
|     T3     | 0.07V      | 3.716V   | 
|     T4     | 0.011 V    | 0V       | 
|     T5     | 0.706 V    | 0.025V   | 
|     T6     | 4.988 V    | 0.032V   | 
|     T7     | 4.992 V    | 4.997V   | 
|            |            |          |
|  **Component** | **Voltage Across (Switch On)** | **Voltage Across (Switch Off)** |
|     R1         |   3.041V                       |   0V                            |          
|     LED1       |   1.878V                       |   0.041V                        | 
|     R2         |   4.36V                        |   0V                            |
|     S1         |   0.005V                       |   4.639V                        | 
|                |                             |                |  
|       | **Current Through (Switch On)** | **Current Through (Switch Off)** |
|  LED1 |   11.25 mA                      |   0.01mA                         |
|  R2   |   4.33 mA                       |   0.01mA                         |

Circuit 3
| Test Point | Voltage (Dim LED) | Voltage (Bright LED) | Voltage (Midpoint 1) | Voltage (Midpoint 2) | Voltage (Midpoint 3) | 
|:----------:|:-------------------:|:--------------------:|:--------------------:|:--------------------:|:--------------------:|
|     T1     | 4.999V     | 4.997V   |          
|     T2     | 4.864V     | 2.026V   | 
|     T3     | 3.228V     | 0.149V   | 
|     T4     | 0V         | 0V       | 
|     T5     | 0.547 V    | 0.628V   | 
|     T6     | 0.555 V    | 0.743V   |  
|            |            |          |
|  **Component** | **Voltage Across (Dim LED)** | **Voltage Across (Bright LED)** | **Voltage Across (Midpoint 1)** | **Voltage Across (Midpoint 2)** | **Voltage Across (Midpoint 3)** | 
|     R1         |   0.143V              |   2.962V                 |          
|     LED1       |   1.635V              |   1.866V                 | 
|     R2         |   0.006V              |   0.114V                 |
|                |                             |                |  
|       | **Current Through (Dim LED)** | **Current Through (Bright LED)** | **Current Through (Midpoint 1)** | **Current Through (Midpoint 2)** |**Current Through (Midpoint 3)** |
|  LED1 |   0.55 mA                     |   10.86mA                        |
|  R2   |   0.01 mA                     |   0.13mA                         |
|  Gain |   


### Part 2 - Motor Driving Circuits
Circuit 4
>*ran out of time*

Circuit 5


## Discussion
***Discussion Question 1:*** How does the current through the LED compare between circuits 1 and 2? 
>


***Discussion Question 2:*** The datasheet mentions a maximum voltage drop ($V_{CE}$) of 1.2V at saturation. We would like a much smaller value, such as the fraction of a volt that you measured in the first circuit across the switch, S1, when it is on. how does your measured $V_{CE}$ compare to the one listed in the datasheet? Do you think we are operating this transistor in the saturation region?
> 
 


## Conclusion


