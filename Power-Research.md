# **Power Research**

####**Power Requirements**
>Power
>- The bow should have sufficient battery for 2 hours of play time with an average at 1 shot per
minute
>- The battery should be concealed within the E-bow

####**Power Output Table**
|      Block      | Voltage Range | Max Current |
|:---------------:|:-------------:|:-----------:|
| Pull Sensor     |         4-5 V |       30 mA |
| Microcontroller |     1.8-5.5 V |     81.8 mA |
| Audio           |        3-12 V |      100 mA |
| LCD Display     |     3.3-4.5 V |      100 mA |   
*Note these are values for the option 1 from each block*   

##**Distribution Board**
![Board](http://i.imgur.com/wt0H7Lv.png)   
Picture: http://media.digikey.com/Renders/Diodes%20Renders/SOT-23-5%20Thin,%20TSOT-23-5_sml.jpg   
Datasheet: [PAM2305AAB330](http://www.alldatasheet.com/datasheet-pdf/pdf/246382/PAM/PAM2305AAB330.html)   
####**Converter Summary**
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

##**Battery**
![Battery](http://i.imgur.com/6MF7Pvh.png)   
Picture: http://ecx.images-amazon.com/images/I/517i7OAAn-L._SL1000_.jpg   
Datasheet: [Anker 2nd Generation Astro Mini](http://www.ianker.com/support/79AN7913S-B2A)  
####**Battery Summary**
| Brand |        Model        |   Input   |  Output |  Weight |  Size (in)  | Capacity |  Cost  | USB Ports |
|:-----:|:-------------------:|:---------:|:-------:|:-------:|:-----------:|:--------:|:------:|-----------|
| Anker | Astromini (2nd Gen) | 5 V 0.8 A | 5 V 1 A |    85 g | 3.7x0.9x0.9 | 3350 mAh |  $9.99 |    Single |
| PNY   | PowerPack T6600     |       n/a | 5 V 1 A | 127.5 g | 4.2x2.4x0.9 | 6600 mAh | $19.99 |      Dual |   

######Option 1 - Astromini (2nd Gen)
The Anker 2nd Generation Astro mini 3350mAh is the preferred selection due to the minimal weight and size.   

######Option 2 - PowerPack T6600
The PNY PowerPack is not a viable option because the dimensions of the device.  It also contains    
additional features that are unnecessary for the device to function, that only increase its cost.   

##**Charger**
![Charge](http://i.imgur.com/DjfEZfB.png)   
Picture: http://ecx.images-amazon.com/images/I/41qJJ1S9PoL.jpg   
Datasheet: [Folding Blade Home Travel Charger OTCBB ACC-39343-301-2 (See Product Description)](http://www.amazon.com/BlackBerry-ACC-39343-301-Original-Micro-USB-Blackberry/dp/B005OD89MY)   
####**Charger Summary**
|    Brand   |                                        Model                                        | Max Current | Voltage Output |  Cost  |
|:----------:|:-----------------------------------------------------------------------------------:|:-----------:|:--------------:|:------:|
| Blackberry | 1.80A Micro USBPremium Folding Blade Home Travel Charger OTCBB ACC-39343-301-2 |      1.80 A |          5V DC |  $9.99 |
| Blackberry | Folding Blade Charger OTCBBACC-39343-301-1 1.80A                                    |      1.80 A |          5V DC | $11.90 |

######Option 1 - Folding Blade Home Travel Charger
The Blackberry 1.80A Micro USB Premium Folding Blade Home Travel Charger is the   
preferred option.  Has the same features as the second option at a lower cost.   
   

######Option 2 - Folding Blade Charger
The Blackberry Folding Blade Charger has the required Micro-USB connection needed to    
recharge the power pack but costs more than the first option, therefore, it was not selected.

##**Power Packaging**   
####**Battery Packaging**
######Option 1 
Mounting the bow into a drill press at about a 10 degree angle.  Drilling a 1” hole about    
3.8 inches deep.  Slide the battery into place and cover with a small cloth.  Multiple    
bit sizes to accomplish this if required. The primary selection consists of the    
drilling method.  A one inch diameter 6 inch length bit costs $6.76.     
This method would conceal the battery in an otherwise unused section of the device.   

######Option 2
3D printing with ABS filament. 
_____
####**Distribution Board Packaging**
######Option 1
3D printing with PLA filament.  Cost per spool $39.99.   
PLA material doesn’t require a heat bed to work with.  The higher material strength allows   
less chance of needing to fix a broken component.  Wood selection was ruled out due to    
additional material costs.  PLA material can be used to create casing for other    
components of the packaging block.   
######Option 2
Making use of cedar and woodworking tools to create a casing.  Placement onto the bow    
with wood glue.  A 3.5” x 3.5” x 8’ cedar board is approximately $25.   
