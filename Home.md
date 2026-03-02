#  Lab 5 - Switch and Control: Transistors  
### Lab Members: Katelyn Grider - Logen Dykes 
### Submission: 3/2/26
***

# Introduction:

The goal of this laboratory exercise was to learn the operation of diodes, LEDs, and bipolar junction transistors (BJTs) when used as switches and current-control devices. Particular emphasis was placed on understanding how a transistor can control larger loads, such as LEDs and DC motors, using relatively small base current. 

During the lab, several circuits were constructed and tested, including an LED driven directly by a switch, an LED driven through a transistor, and a motor control circuit using a transistor and a potentiometer. Voltages were measured at multiple test points and used with Ohm's Law to calculate currents and transistor gain. Results showed that the transistor successfully operated in saturation and enabled control of higher-current loads with a small base current. 

# Methods/Tests

## Equipment and Components

* Digital Multimeter 
* DC Power Supply (5V)
* Resistors: 270Ω, 1kΩ, 2.2Ω
* LED 
* Sliding switch
* DC motor
* NTE 125 diode 
* 1kΩ potentiometer
* TIP31C transistor 

## Procedure Overview

### Part 1 - LED Driving Circuits
1. Measured actual resistor values using the DMM
2. Built the direct-switch LED circuit (Figure 3)
3. Recorded node voltages and calculated LED current
4. Built the transistor LED driver (Figure 4)
5. Measured VBE, VCE, and calculated base and collector currents 
6. Built the variable-brightness transistor circuit (Figure 5)
7. Adjusted the potentiometer to obtain dim midpoint and bright LED conditions
8. Recorded all voltages and calculated IB, IC, gain, and VCE

### Part 2 - Motor Driving Circuit
1. Replaced R1 with 2.2Ω
2. Built the transistor motor control circuit (Figure 6)
3. Adjusted the potentiometer to obtain slow, midpoint, and fast motor speeds 
4. Measured voltages and calculated current and gain  

### Schematics and Pictures

<figure>
 <img width="78" height="288" alt="Screenshot 2026-02-21 at 12 16 23 PM" src="https://github.com/user-attachments/assets/edff032c-1a9a-41a2-99d6-72db0506ac53" />
 <figcaption> Figure 1: Circuit schematic from Lab 5 manual     
</figcaption>
</figure>

***

<figure>
 <img width="230" height="329" alt="Screenshot 2026-02-21 at 12 16 54 PM" src="https://github.com/user-attachments/assets/108c88a1-3cb7-45d4-8c69-322e9f61fa42" />
 <figcaption> Figure 2: Circuit schematic from Lab 5 manual
 </figcaption>
</figure>

***

<figure>
<img width="242" height="298" alt="Screenshot 2026-02-21 at 12 17 16 PM" src="https://github.com/user-attachments/assets/be57aeb4-996b-4175-a76a-eb1d2da06651" />
<figcaption> Figure 3: Circuit schematic from Lab 5 manual
 </figcaption>
</figure>

***

<figure>
<img width="245" height="256" alt="Screenshot 2026-02-21 at 12 17 36 PM" src="https://github.com/user-attachments/assets/d076d7aa-d805-47b8-a31b-735ec1773e04" />
<figcaption> Figure 4: Circuit schematic from Lab 5 manual
 </figcaption>
</figure>

# Results

**Measured Resistor Values**

<figure>

| Resistor | Actual Value |
|---|---|
| 270Ω | 268.6Ω |
| 1kΩ | 985.8Ω |
| 2.2Ω | 2.2Ω |

<figcaption>Table 1: Measured resistor values</figcaption>

</figure>


<figure>

![IMG_9605](https://github.com/user-attachments/assets/f182a602-a0b0-4e91-9b9e-8e838499053f)

<figcaption>Figure 5: Image of resistor measurements</figcaption>

</figure>

### Part 1 - LED Driving Circuits 

**LED Directly Connected to Switch**

<figure>

![IMG_9606](https://github.com/user-attachments/assets/0ba677ef-15bc-431c-9800-81fca746e448)

<figcaption>Figure 6: Image of constructed circuit</figcaption>

</figure>


<figure>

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
<figcaption>Table 2: Table of Figure 1 circuit calculations</figcaption>

</figure>

**LED Through Transistor**

<figure>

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
<figcaption>Table 3: Table of Figure 2 circuit calculations</figcaption>

</figure>


<figure>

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
| R2 (IB) | 0.024 mA | 0.056 mA | 0.089 mA | 0.186 mA |
| Gain (IC/IB) | 109 | 100 | 118 | 58 |
<figcaption>Table 4: Table of Figure 3 circuit values</figcaption>


<img width="534" height="321" alt="image" src="https://github.com/user-attachments/assets/74269521-67b2-46fb-8a6a-ec74d0ac583b" />

<figcaption>Figure 7: I-V plot for VT6 v. IB

<img width="533" height="322" alt="image" src="https://github.com/user-attachments/assets/05d46053-91ec-4c8f-a3ac-2437429cdef2" />
<figcaption>Figure 8: I-V plot for VT6 v. IC

<img width="538" height="314" alt="image" src="https://github.com/user-attachments/assets/256c23bb-7fdd-4836-aab4-2728313f9239" />

<figcaption>Figure 9: I-V plot for VT6 v. Gain

<img width="534" height="319" alt="image" src="https://github.com/user-attachments/assets/7ba889a0-70e2-497f-8b4e-4075d0177560" />

<figcaption>Figure 10: I-V plot for VT6 v. VCE

</figure>

### Part 2 - Motor Driving Circuit 

<figure>

![IMG_9609](https://github.com/user-attachments/assets/aa00fbe2-e83a-456a-ad5e-132f08668b85)
<figcaption>Figure 11: Image of constructed circuit</figcaption>

</figure>

**Controlling Motor Current and Speed**

<figure>

|**Test Point Voltages**|||||
|---|---|---|---|---|
| Test Point | Slow | Mid 1 | Mid 2 | Fast |
| T2 | 4.781 | 4.786 | 4.726 | 4.755 | 
| T3 (VCE) | 1.841 | 1.313 | 0.287 | 0.157 |
| T5 (VBE) | 0.652 | 0.661 | 0.667 | 0.666 |
| T6 | 1.063 | 1.147 | 1.302 | 1.554 |
|**Voltage Across Components**|||||
| Component | Slow | Mid 1 | Mid 2 | Fast |
| R1 | 0.217 | 0.212 | 0.272 | 0.243 |
| LED 1 | 2.940 | 3.473 | 4.439 | 4.598 |
| R2 | 0.411 | 0.486 | 0.635 | 0.888 |
|**Current Through**|||||
| Quantity | Dim | Mid 1 | Mid 2 | Bright | 
| M1 (IC) | 96.6 mA | 96.4 mA | 123.6 mA | 110.5 mA |
| R2 (IB) | 0.417 mA | 0.493 mA | 0.644 mA | 0.901 mA |
| Gain (IC/IB) | 237 | 196 | 192 | 123 |
<figcaption>Table 5: Table of Figure 4 circuit calculations</figcaption>

</figure>

<figure>

<img width="534" height="313" alt="image" src="https://github.com/user-attachments/assets/cd0b0d41-499e-4dda-8d41-f7edc38863d0" />
<figcaption>Figure 12: Graph showing I-V plot of VT6 v. IB</figcaption>

</figure>

<figure>

<img width="523" height="312" alt="image" src="https://github.com/user-attachments/assets/7ebc52de-b1ee-45c6-b766-a9f874fc3410" />
<figcaption>Figure 13: Graph showing I-V plot of VT6 v. IC</figcaption>

</figure>

<figure>

<img width="530" height="317" alt="image" src="https://github.com/user-attachments/assets/48ca155e-62fd-4f3b-adeb-905d2d2ccc4f" />
<figcaption>Figure 14: Graph showing I-V plot of VT6 v. Gain</figcaption>

</figure>

<figure>

<img width="529" height="319" alt="image" src="https://github.com/user-attachments/assets/4789162c-9ce5-4dc4-9ec8-fbb4a11ccaa4" />
<figcaption>Figure 15: Graph showing I-V plot of VT6 v. VCE</figcaption>

</figure>

<figure>

![IMG_9610](https://github.com/user-attachments/assets/e7cac575-32e0-4113-b52a-3fd699f4ba67)
<figcaption>Figure 16: Image showing measurements of components</figcaption>

</figure>


# Discussion

### Discussion Question 1 

In circuit 1 (LED directly connected to the switch), the LED current was approximately 7.49 mA when the switch was on. In Circuit 2 (LED driven by the transistor), the LED collector current was controlled by the transistor and the base drive current. The transistor circuit allowed the LED current to be controlled using a much smaller base current, demonstrating current amplification. Overall, the transistor-enabled circuit provided better current control and switching behavior compared to the direct-switch configuration. 

### Discussion Question 2

The measured VCE when the LED was fully on was approximately 0.085 V, which is significantly lower than the datasheet macimum saturation voltage of 1.2 V. Because the measdured The measured VCE when the LED was fully on was approximately 0.085 V, which is significantly lower than the datasheet maximum saturation voltage of 1.2 V. Because the measured VCE is very small and close to an ideal switch drop, this indicates that the transistor was operating in the saturation region. In saturation, the transistor behaves like a closed switch, which is the desired operating mode for this application. 

### Discussion Question 3

At the fast setting, the measured VCE was approximately 0.157 V. In the LED bright condition, VCE was approximately 0.085 V. The motor circuit, therefore, had a slightly higher voltage drop across the transistor. This difference is expected because the motor draws significantly more current than the LED. Despite the increase, the VCE values remain very low, indicating that the transistor remains in saturation in both circuits. 

### Discussion Question 4

At the fast setting, the motor current was approximately 110 mA. In comparison, the LED circuit required only about 10.8 mA. Although the switch is rated for up to 200 mA at 30 V, using a transistor switch is preferred. The transistor allows a small control to operate a larger load, reduces heat on the mechanical switch, and is better suited for current to operate handling inductive loads like motors. Therefore, while the switch can carry current, the transistor switch is the preferred and safer design choice. 


# Conclusion 

This laboratory exercise demonstrated the practical operation of diodes, LEDs, and bipolar junction transistors as switches and current-control devices. By constructing and testing multiple circuits, the relationship between base current, collector current, and transistor gain was observed experimentally. The measurements confirmed that a small base current can effectively control a much larger collector current, demonstrating the transistor's amplification capability. 

The results also showed that the TIP31C transistor operated in the saturation region when properly driven, as indicated by the low measured VCE values in both the LED and motor circuits. Additionally, the motor control experiment highlighted the advantage of using a transistor switch. Overall, the lab reinforced key concepts of transistor switching behavior, current control, and proper circuit design practices for driving both low- and higher-power loads. 
