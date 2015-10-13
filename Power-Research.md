# **Power Research**

##**Power Requirements**
>Power
>- The bow should have sufficient battery for 2 hours of play time with an average at 1 shot per
minute
>- The battery should be concealed within the E-bow

##**Power Output Table**
|      Block      | Voltage Range | Max Current |
|:---------------:|:-------------:|:-----------:|
| Pull Sensor     |         4-5 V |       30 mA |
| Microcontroller |     1.8-5.5 V |     81.8 mA |
| Audio           |        3-12 V |      100 mA |
| LCD Display     |     3.3-4.5 V |      100 mA |   
*Note these are values for the option 1 from each block*   

##**Distribution Board**

###*Converter Comparison Table*
|        Brand        |     Model     | Max Output Current | Efficeincy | Output Voltage Range | Input Voltage Range | Size (mm) |  Cost |
|:-------------------|:-------------:|:------------------:|:----------:|:--------------------:|:-------------------:|:---------:|:-----:|
| Diodes Incorporated | PAM2305AAB330 |              4-5 V |      98% |              2.5-5 V |           1.2-5.5 V |   3x3x0.8 | $0.58 |
| Texas Instruments   | TPS63000DRCR  |          1.8-5.5 V |    92% |            1.2-5.5 V |           1.8-5.5 V |     3x3x1 | $3.15 |

######Option 1 - PAM2305AAB330
Option one is selected due to the efficiency of operation of the buck converter over the boost-
buck at 100mA.  Smaller size is also a benefit.  The final board size in both cases expect 
dimensions of (2.5”L x 3”W x 1.2H”). Below is the Efficiency vs. Output Current graph for this model.   
![Op1](http://i.imgur.com/BiA6IQB.png)   
[Source](http://www.diodes.com/_files/datasheets/PAM2305.pdf)   

######Option 2 - TPS63000DRCR
The TPS chip selection has a lower output efficiency. The TPS chip also has a much   
higher cost with more pins to soldier.  This is why it is a secondary choice.   
Below is the Efficiency vs. Output Current graph for this model.    
![Op2](http://i.imgur.com/hFoscFe.png)   
[Source](http://www.ti.com/lit/ds/symlink/tps63001.pdf)   
