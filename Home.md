Welcome to the BAE305-SP25-Lab-2 wiki!
# Laboratory Report for Lab 2 of BAE305 Spring 2025
# Lab 2: For Good Measure - Basic Circuits
* By: Philip Caldbeck & McKenzie Pickard
* 10 February 2025
# Summary
Understanding the complexities of complicated circuitry starts with an understanding of the fundamentals. In this lab, our group explored concepts within electrical circuit analysis using theories of superposition as well as Norton's and Thevenin's theories. To do so, we used our existing understanding of three basic laws: Kirchoff's Voltage Law (KVL), Kirchoff's Current Law (KCL), and Ohm's Law. Our group created a cricuit using a soldering iron with multiple resistors in series and a prototype circuit of parallel resistors. These two circuits served as the base on which we conducted the entire lab procedure. We were able to use these circuits to compare our measured and calculated values for the currents and voltages and verify that KVL, KCL, and the principles of superposition hold true. 


## Materials
* Safety Goggles
* Resistors
   * 1kΩ
   * x2 of 2.2kΩ
   * 5.1kΩ
   * 4.7kΩ
   * 6.8kΩ
   * 15kΩ
   * 220kΩ
# Assembly Procedure
### Part 1: Series Circuit
* Clear the work area of any flammable or ignitable materials and familiarize yourself with the location of the nearest fire extinguisher. 
* Apply PPE including, but not limited to, safety glasses, closed toed shoes, longsleeve shirt, and a respirator/extraction fan if needed.
* Collect a soldering iron, solder wire, solder protoboard, and a 1 kΩ, 2.2 kΩ, and 5.1 kΩ resistor.
* Begin by arranging the resistors in series as shown in **Figure 1**
* Carefully bond the resistors to the solder protoboard using the soldering iron and the solder wire.
* Once complete, unplug the soldering iron and remove it from the workstation. Allow the newly created circuit to cool completely before attempting to move it.

![Series Circuit Soldered Breadboard](https://github.com/PhilipCaldbeck/BAE305-SP25-Lab-2/blob/main/IMG_3499.jpg?raw=true)
**Figure 1: Resistors in Series Circuit**

### Part 2: Parallel Circuit
* Remove unnecessary parts or equipment from the work area and collect a prototyping breadboard, a 4.7 kΩ, 6.8 kΩ, 15 kΩ, 220 kΩ, and a 2.2 kΩ resistor.
* Arrange the resistors as shown in **Figure 2**.
* Connect the circuit to the power source.
* Repeat these steps for the circuit shown in **Figure 3**.
![](https://github.com/PhilipCaldbeck/BAE305-SP25-Lab-2/blob/main/figure%202.png)
**Figure 2: Parallel circuit including R5**
![](https://github.com/PhilipCaldbeck/BAE305-SP25-Lab-2/blob/main/IMG_3501.jpg)
**Figure 3: Parallel circuit with R5 removed**

## Test Equipment
* A digital Multimeter
* A DC Power Supply
* A Soldering Iron
    * A roll of solder wire
* Solder Protoboard
## Test Procedures
* When soldering the series circuit to the solder breadboard, make sure to solder it on the bottom side as it is neater and easier to do. It might also help to push down the resistors and cables so it is not all over the place.
* To verify KVL, set the DMM to voltage mode, and measure the voltage drop across each resistor in the series circuit while making sure that the leads are properly connected.
* To verify KCL, set the DMM to current mode and measure the current through each branch of the parallel circuit. 
* To calculate Thevenin Equivalent Values, make sure R5 is removed from the circuit and that the voltage (VTH) and resistance (RTH) were calculated based on the open-circuit voltage and the short-circuit current measurements. 

# Results
| Resistor Colors | Given Value (Ω) | Measured Value (Ω) |
| :---------------: | :-----------: | :--------------: |
| Brown, Black, Red, Gold | 1k | 0.981k | 
| Red, Red, Red, Gold | 2.2k | 2.168k |
| Red, Red, Red, Gold | 2.2k | 2.172k |
| Green, Brown, Red, Gold | 5.1k | 5.031k | 
| Yellow, Purple, Red, Gold | 4.7k | 4.650k |
| Blue, Grey, Red, Gold | 6.8k | 6.75k |
| Brown, Green, Orange, Gold | 15k | 14.72k |
| Red, Red, Yellow, Gold | 220k | 217.9 |

Table 1: Measured values of each resistor used in the lab. 

| Resistor | Voltage Drop | Current in Circuit | 
| :--------: | :------------: | :------------------: |
| 1kΩ | 1.2 V | 1.23 mA |
| 2.2kΩ | 2.652 V | 1.23 mA | 
| 5.1kΩ | 6.152 V | 1.23 mA | 

Table 2: Series Circuit values

| | Measured|
|:--:|:--:|
|VL (Voltage across R5/RL) | 3.548 V |
| IL (Current through R5/RL) | 1.62 mA |

Table 3: Parallel Circuit, measure load voltage and current

| Current| Measured Currents| Calculated Currents|
|:--:|:--:|:--:|
|I1 (IR2) | 2.57 mA | 0.489 mA|
|I2 (IR2) | 0.48 mA | 0.445 mA|
|I3 (IR4) | 0.48 mA | 0.0441 mA|

Table 4: Currents Comparison

| Voltage | Measured Magnitude | Calculated Voltage |
| :---: | :---: | :---: |
| V1 | 2.306 V | 2.30 V |
| V2 | 3.043 V | 3.03 V|
| V3 | 6.64 V | 6.68 V |
| V4 (same as V5) | 9.69 V | 9.70 V |

Table 5: Parallel Circuit Voltage Comparisons

| Power Dissipated by: | Value |
|:--:|:--:|
| R1 | 1.124 mW |
| R2 | 1.347 mW |
| R3 | 2.970 mW |
| R4 | 0.428 mW |
| Branch 1 | 1.124 mW |
| Branch 2 | 4.317 mW |
| Branch 3 | 0.428 mW |
| Total Power Dissipated | 5.869 mW |
| Power in | 5.868 mW |

Table 6: Calculated Power Values for the Parallel Circuit

| |Calculated |
|:--:| :----: |
| VTH | 9.7012 kV |
| IN | 0.39541 mA | 
|RTH | 24.535 kΩ |
| VL | 0.969 V | 
| IL | 0.440 mA |

Table 7: Thevenin-Norton Equivalents

# Discussion
### Discussion Question 1
How much power does each resistor dissipate? Each branch? Total
power? Is the power in equal to the power out?

* For how much power each resistor and branch dissipates, refer to Table 6. The power in does equal the power out as 5.869 mW = 5.868 mW.
### Discussion Question 2
Does ITH = IL?

* The ITH value is not equal to the IL value. The Norton current isn't equal to the load current because the ITH > IL. In order for IL to be equal to ITH, it would require a short circuit placed across the output terminals. The values calculated are 0.489 mA > 0.440 mA.

# Conclusion
This lab featured several concepts and skills of importance to both analyzing circuits and building them. On the practical side, we were able to develop skills in soldering. This lab allowed us to practice this important skill in a controlled environment and do so with a simple circuit. We will certainly expand upon this skill later in the semester once we begin fabricating our projects, so developing this skill now is crucial.

On the theory side, we were able to confirm the validity of Kirchoff's current and voltage laws. Using values from **Table 5**, consider the following two loops: 
The first loop, which consists of a 12V power source, V1 (voltage across R1), V2 (voltage across R2) , and V3 (voltage across R3), yields approximately: 0V = -12V + 2.306V + 3.043V + 6.64V. A similar analysis using the calculated values yields approximately the same result.

The second loop, which consists of a 12V power source, V1, and V4 (voltage across R4), yields approximately:
0V = -12V + 2.306V + 9.69V. Using the calculated values for V1 and V4 yields approximately the same result.

Thus, our measured values confirm KVL.

In addition, our values for current satisfy the junction rule (or Kirchoff's Current Law). Using **Table 4**, we can see that our calculated values do align with the junction rule. Consider the following: I1 = I2 + I3, for which I1 = 0.489mA ≈ 0.445mA + 0.0441mA ≈ I1 + I3

Thus, our measured values confirm KCL.

Unfortunately, an error during the measurement procedure does not allow use to compare our measured current values to the calculated values. We would need to repeat the current measurement to update these recorded values. The value of I1 = 2.57mA and I3 = 0.48mA does not make sense when compared to the calculated values.