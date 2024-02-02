# Lab 3 Report - Transistors as Switches *****Incomplete***

Group members:
* Anastasia Myers
* Lauren Shackleford
* Rebecca Stacy
>
Date: 2/1/2024

## Summary
The purpose of this lab was to familiarize students with diodes and transistors and how the real components behave differently from the ideal components that we see in class. In this lab we used a bipolar junction transistor (BJT) to demonstrate how current through the resistor effects gain, and how there is a voltage difference between the collector and emitter, which is ignored in an ideal transistor. We also used a light emitting diode (LED) to demonstrate how current flows through a diode when in a circuit with a transistor. 

## Equipment

- Power Supply: Global Specialties 1403
- Digital Multi-meter: Fluke 87
- JAMECO ValuePro Breadboard
- Resistors: 2.2Ω, 270Ω, 1kΩ
- LED (any type)
- Sliding switch (from the Sparkfun inventor’s kit)
- Electric motor (from the Sparkfun inventor's kit)
- NTE 125 diode
- 1kΩ trimmer potentiometer
- TIP31C transistor

## Testing, Design, and Methods

### Part 1 - LED Driving Circuits
#### Circuit 1 - An LED directly connected to a switch
1. Construct the circuit below on a breadboard. 
 
| ![Lab3Cicuit1](https://github.com/laurshack/BAE305-SP24-Lab3/assets/130409872/a859f761-ee80-4d84-8a49-85f51a96f7fc) |
| :--: |
| *Figure 1* |

2. Measure the voltages at each labeled arrow with respect to ground. Take measurements with the switch both on and off. 
3. Measure the voltages across each component. Take measurements with the switch both on and off. 
4. Calculate the current through LED 1 with the switch both on and off. 

#### Circuit 2 - LED driven by a transistor with a fixed current

1. Construct the circuit below on a breadboard. 

| ![Lab3Circuit2](https://github.com/laurshack/BAE305-SP24-Lab3/assets/130409872/13466f73-3eea-4116-aa23-9d7e69acc851) |
| :--: |
| *Figure 2* |

2. Measure the voltages at each labeled arrow with respect to ground. Take measurements with the switch both on and off. 
3. Measure the voltages across each component. Take measurements with the switch both on and off. 
4. Calculate the currents through LED 1 and R2 with the switch both on and off. 

#### Circuit 3 - Controlling LED current using a transistor

1. Construct the circuit below on a breadboard.

| ![image](https://github.com/laurshack/BAE305-SP24-Lab3/assets/156240511/978b83d2-59da-47e7-ad7e-bf3ae67aa543) |
| :--: |
| *Figure 3* |

2. Turn the potentiometer(R3) until the LED is just barely visible. Record voltage level. 
3. Measure the voltages at T1-T6 with respect to ground.
4. Measure the voltages across each component.
5. Turn the potentiometer until the LED has just reached its full brightness. Record voltage level. 
6. Repeat steps 3 and 4 at the new bright voltage. 
7. Use the potentiometer to pick 3 midpoint voltages between the dim and bright settings and record the voltages at points T2, T3, T5, and T6 for each. 
8. Measure the voltages across each component at each midpoint. 
9. Calculate current across LED 1 and R1, and the gain across the transistor at both the dim and bright voltages and at each midpoint.   

### Part 2 - Motor Driving Circuit 
#### Circuit 4 - Turning motor on and off using a transistor

1. Construct the circuit below on a breadboard.

| ![image](https://github.com/laurshack/BAE305-SP24-Lab3/assets/156240511/240c4353-63f4-4685-907f-d2d7204e8c4f) |
| :--: |
| *Figure 4* |

2. Measure the voltages at each labeled arrow with respect to ground. Take measurements with the switch both on and off. 
3. Measure the voltages across each component. Take measurements with the switch both on and off. 
4. Calculate the currents through M1 and R2 with the switch both on and off. 

#### Circuit 5 - Controlling motor current and speed using a transistor

1. Construct the circuit below on a breadboard.

|![image](https://github.com/laurshack/BAE305-SP24-Lab3/assets/156240511/0ca0e695-96c2-4136-acbe-876b6d0d7352)|
| :--: |
| *Figure 5* |

2. Turn the potentiometer(R3) until the motor just barely starts to move. Record voltage level. 
3. Measure the voltages at T1-T6 with respect to ground.
4. Measure the voltages across each component.
5. Turn the potentiometer until the motor has just reached its full speed. Record voltage level. 
6. Repeat steps 3 and 4 at the new fast voltage. 
7. Use the potentiometer to pick 3 midpoint voltages between the slow and fast settings and record the voltages at points T2, T3, T5, and T6 for each. 
8. Measure the voltages across each component at each midpoint. 
9. Calculate current across M1 and R1, and the gain across the transistor at both the slow and fast voltages. 

## Results

*Table 1.* Real values of the resistors
| Resistor (nominal value) | Actual value (Ohm) |
|:------------------------:|:------------------:|
|   270                    |  269.4             |
|   1k                     |  987               |
|   2.2                    |  2.4               |

### Part 1 - LED Driving Circuits
*Table 2.* Circuit 1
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

*Table 3.* Circuit 2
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
- Use the fine control in the power supply to make sure the transistor is in the saturation region. What should you see happen to $I_{C}$ as you change the voltage?
In the saturation region, $I_{C}$ is greater than $I_{C_{max}}$


*Table 4.* Circuit 3
| Test Point     | Voltage (Dim LED) | Voltage (Bright LED) | Voltage (Midpoint 1) | Voltage (Midpoint 2) | Voltage (Midpoint 3) | 
|:----------------:|:-------------------:|:--------------------:|:--------------------:|:--------------------:|:--------------------:|
|     T1     | 4.999V     | 4.997V   |           
|     T2     | 4.864V     | 2.026V   | 4.402V |
|     T3 ($V_{CE}$)     | 3.228V     | 0.149V   | 2.688 V |
|     T4     | 0V         | 0V       | 
|     T5  ($V_{BE}$)    | 0.547 V    | 0.628V   | 0.585V |
|     T6     | 0.555 V    | 0.743V   | 0.585V |
|            |            |          |
|  **Component** | **Voltage Across (Dim LED)** | **Voltage Across (Bright LED)** | **Voltage Across (Midpoint 1)** | **Voltage Across (Midpoint 2)** | **Voltage Across (Midpoint 3)** | 
|     R1         |   0.143V              |   2.962V                 |      0.599V|    
|     LED1      |   1.635V              |   1.866V                 | 1.713V
|     R2         |   0.006V              |   0.114V                 | 0.022V |
|                |                             |                |  
|       | **Current Through (Dim LED)** | **Current Through (Bright LED)** | **Current Through (Midpoint 1)** | **Current Through (Midpoint 2)** |**Current Through (Midpoint 3)** |
|  LED1 ($I_{C}$) |   0.55 mA                     |   10.86mA                        |2.30mA|
|  R2 ($I_{B}$)    |   0.01 mA                     |   0.13mA                         |0.03mA|
|  Gain ($I_{C}/I_{B}$)   |   55 | 83.54 |93.33|
> Data for Midpoints 2 & 3 were not collected due to time constraints


| ![image](https://github.com/laurshack/BAE305-SP24-Lab3/blob/main/wiki_images/Lab3Graph2.JPG) |
| :--: |
| *Figure 6* - Plot of $V_{CE}$ vs Current |


### Part 2 - Motor Driving Circuits

> We did not have time to complete this section in class.


## Discussion
#### ***Discussion Question 1:*** How does the current through the LED compare between circuits 1 and 2? 

The current through the LED is the same in both circuits. The current calculated is 11.25mA with the switch on, and 0.01mA with the switch off in both circuits 1 and 2. 


#### ***Discussion Question 2:*** The datasheet mentions a maximum voltage drop ($V_{CE}$) of 1.2V at saturation. We would like a much smaller value, such as the fraction of a volt that you measured in the first circuit across the switch, S1, when it is on. how does your measured $V_{CE}$ compare to the one listed in the datasheet? Do you think we are operating this transistor in the saturation region?
> 
The measured value of $V_{CE}$ was 0.07V with the switch on. This is a much smaller value than the given maximum voltage drop of 1.2V, which means that the transistor is operating in the saturation region. 
 


## Conclusion
This lab introduced a new circuit component, the transistor to us. At the base level, a transistor is described as being able to amplify or switch electrical signals. Transistors are common in the field and basic knowledge of them will be helpful in the future. We also worked with a potentiometer for the first time, this component can be used to control voltage. In part one we compared two circuits, one with an LED in series with a switch, and a second which included an LED, a transistor, and a switch. When comparing these two circuits we were able to observe that the switch had the same effect on the LED regardless of the transistor's presence. For the second part of the lab, we constructed a circuit with an LED, a potentiometer, and a transistor. With this circuit, we compared voltage measurements when the LED was very dim and very bright. We were supposed to observe the differences in voltage drops for multiple intermediate points but we ran out of time. This part of the lab demonstrated that $I_{C}$ produced by a real transistor fluctuates with $V_{CE}$. This meant that our gain was not constant in the real transistor, unlike in an ideal transistor. Before the lab we also learned about saturation regions of transistors and what they would look like graphically and within a circuit.

