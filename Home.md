#  Lab 5 - Switch and Control: Transistors  
### Lab Members: Katelyn Grider - Logen Dykes 
### Submission: 3/2/26
***

## Introduction:

The goal of this laboratory exercise was to learn the operation of diodes, LEDs, and bipolar junction transistors (BJTs) when used as switches and current-control devices. Particular emphasis was placed on understanding how a transistor can control larger loads, such as LEDs and DC motors, using relatively small base current. 

During the lab, several circuits were constructed and tested, including an LED driven directly by a switch, an LED driven through a transistor, and a motor control circuit using a transistor and a potentiometer. Voltages were measured at multiple test points and used with Ohm's Law to calculate currents and transistor gain. Results showed that the transistor successfully operated in saturation and enabled control of higher-current loads with a small base current. 

## Methods/Tests

### Equipment and Components

* Digital Multimeter 
* DC Power Supply (5V)
* Resistors: 270Ω, 1kΩ, 2.2Ω
* LED 
* Sliding switch
* DC motor
* NTE 125 diode 
* 1kΩ potentiometer
* TIP31C transistor 

### Procedure Overview

**Part 1 - LED Driving Circuits**
1. Measured actual resistor values using the DMM
2. Built the direct-switch LED circuit (Figure 3)
3. Recorded node voltages and calculated LED current
4. Built the transistor LED driver (Figure 4)
5. Measured VBE, VCE, and calculated base and collector currents 
6. Built the variable-brightness transistor circuit (Figure 5)
7. Adjusted the potentiometer to obtain dim midpoint and bright LED conditions
8. Recorded all voltages and calculated IB, IC, gain, and VCE

**Part 2 - Motor Driving Circuit**
1. Replaced R1 with 2.2Ω
2. Built the transistor motor control circuit (Figure 6)
3. Adjusted the potentiometer to obtain slow, midpoint, and fast motor speeds 
4. Measured voltages and calculated current and gain  

**Schematics and Pictures**


> Figure 3 circuit schematic from Lab 5 manual


> Figure 4 circuit schematic from Lab 5 manual


> Figure 5 circuit schematic from Lab 5 manual


> Figure 6 circuit schematic from Lab 5 manual

> Photos of breadboard setups 

## Results

**Measured Resistor Values**
| Resistor | Actual Value |
|---|---|
| 270Ω | 268.6Ω |
| 1kΩ | 985.8Ω |
| 2.2Ω | 2.2Ω |
> Table 1 

### Part 1 - LED Driving Circuits 

**LED Directly Connected to Switch**
| Test point | Switch On (V) | Switch Off (V) |
|---|---|---|
| T2 | 2.012 |4.998 |
| T3 | 0 | 3.593 |
|**Voltage Across Components**|||
| Component | Switch On (V) | Switch Off (V) |
| R1 | 2.986 | 0 |
| LED1 | 2.012 | 1.385 |
| S1 | 0 | 3.613 |
|**Current Through**|||
| Component | Switch On (V) | Switch Off (V) |
| LED 1 | 7.49mA | 5.15mA |
> Table 2 

**LED Through Transistor**
| Test point | Switch On (V) | Switch Off (V) |
|---|---|---|
| T2 | 2.040 | 4.987 |
| T3 (VCE) | 0.019 | 3.631 |
| T5 (VBE) | 0.686 | -0.582 |
| T6 | 4.986 | -0.582 |
|**Voltage Across Components**|||
| Component | Switch On (V) | Switch Off (V) |
| R1 | 2.948 | 0 |
| LED 1 | 2.021 | 1.377 |
| R2 | 4.312 | 0 |
| S1 | 0 | 4.987 |
|**Current Through**|||
| Component | Switch On (V) | Switch Off (V) |
| LED 1 (IC) | 0.0707mA | 0.0135mA |
| R2 (IB) | 0.695mA | 0 |
> Table 3

**Controlling LED Current Using a Transistor**
|**Test Point Voltages**|||||
|---|---|---|---|---|
| Test Point | Dim | Mid 1 | Mid 2 | Bright |
| T2 | 4.295 | 3.499 | 2.188 | 2.102 | 
| T3 (VCE) | 2.378 | 1.591 | 0.201 | 0.085 |
| T5 (VBE) | 0.575 | 0.594 | 0.613 | 0.617 |
| T6 | 0.599 | 0.649 | 0.701 | 0.800 |
|**Voltage Across Components**|||||
| Component | Dim | Mid 1 | Mid 2 | Bright |
| R1 | 0.703 | 1.499 | 2.810 | 2.896 |
| LED 1 | 1.917 | 1.908 | 1.987 | 2.017 |
| R2 | 0.024 | 0.055 | 0.088 | 0.183 |
|**Current Through**|||||
| Quantity | Dim | Mid 1 | Mid 2 | Bright | 
| LED1 (IC) | 2.62 mA | 5.58 mA | 10.46 mA | 10.78 mA |
|R2 (IB) | 0.024 mA | 0.056 mA | 0.089 mA | 0.186 mA |
| Gain (IC/IB) | 109 | 100 | 118 | 58 |
> Table 4

### Part 2 - Motor Driving Circuit 

