## **Power Prototyping**
Jarod Feller completed the power block prototyping. All components used were the ones selected during the research phase.   

####**Block Diagram**
![Imgur](http://i.imgur.com/JY02w7O.png)   
##**Distribution Board**

####**Required Components**
|                   Item                  | Quantity |
|:---------------------------------------:|:--------:|
| PAM2305AAB330                           | 1        |
| 4.7uH Inductor                          | 1        |
| 10uF Capacitors                         | 2        |
| 1000uF Capacitors                       | 2        |
| 2.5” L x 3” W Double Sided Copper Board | 1        |
| RightAngle 2 pin headers                | 5        |   

####**Schematic**
![Imgur](http://i.imgur.com/GvB9fiz.png)  
DistributionBoardv1.3 includes vertical headers. DistributionBoardv1.3 includes a ground plane and allows smaller dimensions for the board.   
####**Ultiboard Layout**
![Imgur](http://i.imgur.com/xfjoZH1.png)
####**Measured Outputs**
| Voltage Input | Current Input Limit | Desired Output Voltage | Measured Output |
|:-------------:|:-------------------:|------------------------|-----------------|
| 5 V           | 100 mA              | 5 V                    | 4.988 V         |
| 5 V           | 100 mA              | 3.3 V                  | 3.3118 V        |   

##**Battery**
The required current output for the device is 342mA.  Testing the battery with a 550mA current
output 1.6 times the required amount.  2.565 Watt output split among quarter watt resistors as 
shown below in the Battery Testing Schematic.   
####**Required Components**
|                   Item                  | Quantity |
|:---------------------------------------:|:--------:|
| Anker 2nd Generation Astro mini 3350mAh | 1        |
| 6’ Micro USB extension cable            | 1        |
| 100ohm (1/4) Watt Resistor              | 11       |   
####**Schematic**
![Imgur](http://i.imgur.com/kH3glXS.png)   
####**Measured Outputs**
![Imgur](http://i.imgur.com/ycVUF6r.png)   
PowerBank output stops at one hour and thirty minutes.  Full charge of the Powerbank necessary 
for another test.  Device is not at full capacity for data shown.   
####**Prototyping Pictures**  
![BatteryPrototype](http://i.imgur.com/4l1wBvX.jpg)
Shown is the battery being tested to see total mAh available using the estimated current draw of the bow.   
##**Charger**
####**Required Components**
|                             Item                             | Quantity |
|:------------------------------------------------------------:|:--------:|
| BlackBerry 1.80A Micro USB Premium Folding Blade Home Travel | 1        |
| 510 ohm (1/4) watt resistor                                  | 56       |
| Digital Multi-Meter                                          | 1        |
| Various Length Wires                                         | 1        |   

####**Schematic**
![Imgur](http://i.imgur.com/VmaKoet.png)   

####**Prototyping Picture**
![Charger](http://i.imgur.com/KYQYTFM.jpg)   
Pictured is the charger for the battery.   
##**Power Packaging**
All power packaging parts are 3-D printed.   
####**3-D Printing Material**
|                   Item                   | Quantity |
|:----------------------------------------:|:--------:|
| Items Quantity PLA Filament 1.75mm 0.5kg | 1        |
####**Handle**
![Imgur](http://i.imgur.com/sa0jzH2.png)   
This handle will go on the wooden frame of the bow to house the battery. The user's hand will slide into the gap and hold on to the bow.   
![HandlePrinted](http://i.imgur.com/aih2gOX.jpg)   
This is the finished 3-D printed handle for the battery casing.
#####Dimensions
|       Dimension       |     Value     |
|:---------------------:|:-------------:|
| Width                  | 1.1 in       |
| Length                 | 3.617 in     |
| Height                 | 5.876 in     |
| Mounting hole diameter | 0.2 in       |
| Cylinder Diameter      | 0.9375 in    |
| Clip Length            | 0.396 in     |
| Clip Width             | 0.591 in     |
| Clip Height            | 0.236 in     |
| Clip Inner Dimension   | 0.079 in     |   
####**Mounting Cap**
![Imgur](http://i.imgur.com/hpNK9Ze.png)     
This is the CAD drawing of the mounting cap, meant to go over the battery with a hole for the USB connector.   
![MountingCapPrinted](http://i.imgur.com/sxeHDEy.jpg)
This is the finished 3-D printed mounting cap.  
#####Dimensions
|       Dimension       |     Value     |
|:---------------------:|:-------------:|
| Inner Cylinder Diameter | 0.9375 in    |
| Outer Cylinder Diameter | 1.1 in       |
| Clip Cylinder Diameter  | 0.079 in     |
| Rectangle Length        | 0.6875 in    |
| Rectangle Width         | 0.34375 in   |   

####**Distribution Board**
![Imgur](http://i.imgur.com/8923k6n.png)    
This is a bottom-view of the distribution board packaging.
![Imgur](http://i.imgur.com/XwBRCt2.png)   
This is a top-view of the distribution board packaging.   
![DistributionBoardPrinted](http://i.imgur.com/YszkdUU.jpg)
This is the finished 3-D printed distribution board packaging.
#####Dimensions
|       Dimension       |     Value     |
|:---------------------:|:-------------:|
| Total Length          | 1.47 in       |
| Total Width           | 1.48 in       |
| Total Height          | 0.543 in      |
| Through Hole Diameter | 0.112 in      |
| USB Port Length       | 0.645 in      |
| USB Port Height       | 0.285 in      |
| Lip Height            | 0.00787402 in |