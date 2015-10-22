# **IR Research**

####**IR Requirements**
>Attacking
>- If the bow is destroyed, (reaches 0 health) it should send short range damage packets in all
directions
>- At full strength the bow should have a range of at least 100 ft with a spread of <10°

##**Short Range Emitter**
![SRE](http://i.imgur.com/0vjnqEz.png)   
Picture: http://www.mouser.com/images/osramoptosemiconductor/lrg/SFH4846_DSL.JPG   
Datasheet: [SFH 4866](http://www.osram-os.com/Graphics/XPic8/00158932_0.pdf/SFH%204846,%20Lead%20(Pb)%20Free%20Product%20-%20RoHS%20Compliant.pdf)    
####**Short Range Emitter Summary**
|    Brand   |   Model   | Wavelength | Beam Angle |
|:----------:|:---------:|:----------:|:----------:|
| OSRAM      | SFH 4846  |     950 nm |     40 deg |
| Kingbright | AA3528F3S |     950 nm |    120 deg |

######Final Decision
Both emitters are roughly the same price when it comes down to quantity vs. range.   
Either will work, but for accuracy's sake option 1 will be chosen.   
##**Long Range Emitter**

##**Long Range Emitter**
![LRE](http://i.imgur.com/2e20bYB.png)   
Picture: http://uk.farnell.com/productimages/standard/en_GB/42731191.jpg   
Datasheet: [TSAL5100](http://www.farnell.com/datasheets/138765.pdf)   
####**Long Range Emitter Summary**
|  Brand |   Model   | Wavelength | Beam Angle |
|:------:|:---------:|:----------:|:----------:|
| Vishay | TSAL5100  |     940 nm |      5 deg |
| Vishay | AA3528F3S |     940 nm |     10 deg |

######Final Decision
The first long range emitter was chosen because it has a 5 degree spread vs a 10 degree spread.   
This will allow the emitter to cover a more precise area. A 10 degree spread may fall too  
wide over a long range.  

##**Digital Potentiometer**
####**Digital Potentiometer Summary**
|         Brand        | Max Resistance |
|:--------------------:|:--------------:|
| SparkFun             |          10 kΩ |
| Microchip Technology |           5 kΩ |

######Final Decision
The first digital potentiometer was chosen because it has a larger range (10K vs 5K).    
With a larger potentiometer, it will be easier to vary the signal going to the IR emitters.   

##**IR Receiver**
![IR](http://i.imgur.com/MBSHrPg.png)   
Picture: http://www.mouser.com/images/microsites/lbrmold.jpg   
Datasheet: [TSOP34156](https://www.pololu.com/file/0J19/TSOP34156.pdf)   
####**IR Receiver Summary**
|   Brand   |   Model   | Carrier Frequency | Cost  |
|:---------:|:---------:|:-----------------:|-------|
| Vishay    | TSOP34156 |            56 kHz | $0.48 |
| Fairchild | QSE133    |            56 kHz | $0.61 |   
######Final Decision
The first receiver was chosen because both receivers are 56 kHz, but the first is cheaper.