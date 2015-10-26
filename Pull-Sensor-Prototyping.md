## **Pull Sensor Prototyping**
The pull sensor block was prototyped by Trevor Eckert, and he also wrote and compiled the pull sensor logic.   
The same AndyMark String Potentiometer was used that was researched earlier for this block. 
####**Block Diagram**
![Block](http://i.imgur.com/hG6eGLV.png)
####**Hardware Inputs**
|   Input Name  |                                        Description of Signal                                        |          Expected Range         |
|:-------------:|:---------------------------------------------------------------------------------------------------:|:-------------------------------:|
| User Input    | This is the String Potentiometer that is used as a variable resistor to have variable voltage drops | A string of range approx. 12 in |
| Power         | A 5V line that runs from the string pot                                                             | 5V – 4.8V                       |
| Analog Signal | This signal comes from the 1k resistor with respect to ground and goes into the ADC pin.             | 2.2V – 0.85V                    |

####**Software Functions**
| Function Name |                                                Description of Expected Outputs to Function                                               | Input Parameters | Return Value          |
|:-------------:|:----------------------------------------------------------------------------------------------------------------------------------------:|:----------------:|-----------------------|
| DrawBow       | This function handles the main functionality of how far the string is drawn back. Will output the range of what the ADC values fall under | ADC Range        | Int values 460-180(0) |

####**Prototype Schematic**
![Schem](http://i.imgur.com/hyboFHr.png)

####**Prototype Software Flowchart**
![Flow](http://i.imgur.com/IRnw8Qj.png)   

####**Prototyping  Pictures**
![Prototype](http://i.imgur.com/1T9OuR7.png)   
The Red LED represents the bow being knocked (the string potentiometer starting to be pulled), and the array of white LEDs lit up as the string potentiometer was pulled back, representing the power of the draw strength increasing as the user draws back the bow.   

####**Prototype Testing Outputs**
![ADC](http://i.imgur.com/HwH3h2b.png)
This graph represents the voltage across the ADC pin as the string potentiometer is pulled, increasing the resistance between the source voltage and the pin.   
![Discrete](http://i.imgur.com/qIwoiLE.png)
This graph represents all the discrete digitized values that are read in over the ADC pin into the software. The range is from a little above 450 to 200.