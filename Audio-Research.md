# **Audio Research**

##**Audio Requirements**
> Audio   
>  - An indication must be heard when an arrow is knocked, as the arrow is drawn, and when the arrow is released   
>  - The indication for an arrow being drawn should play constantly, and vary in volume with the current draw strength   
>  - The noise for release should be proportional to the strength of the draw   
>  - It must also indicate when it is in cool down   

##**SD Card Reader**
![SD](http://i.imgur.com/ejDnyNj.jpg) 
Picture: http://www.adafruit.com/images/970x728/2133-00.jpg  
Datasheet: [Audio FX Sound Board (See Description)](http://www.adafruit.com/products/2133)
####**SD Card Reader Summary**
|    Brand   |             Model            |    Size (in)   | Memory (GB) |  Price |
|:----------:|:----------------------------:|:--------------:|:-----------:|:------:|
| Adafruit   | Audio FX Sound Board         |       1.9x0.85 | 2 MB Flash  | $19.95 |
| Adafruit   | microSD Card Breakout Board+ |         1x1.25 | 4           | $14.95 |
| 4D Systems | SOMO-II Audio Sound Module   |        0.8x0.8 | 32          | $25.00 | 
| TFT LCD    | ILI9340                      | 2.2 (diagonal) | 4           | $24.95 | 

######Option 1 - Audio FX Sound Board
The Audio FX Sound Board was researched and chosen as the best option during the    
protoyping phase. The original option chosen was option 2 below, but Michael was   
never able to get it working properly. The Audio FX Sound Board was being successfully   
used by other teams already, and its price and shipping time fit into the team's schedule   
better than any of the other backup options.

######Option 2 -  mircoSD Card Breakout Board+
The second option selected is the Breakout Board from Adafruit.com. This board can    
support a 4GB micros which is more than adequate for the file sizes that will be     
used for the audio. Out of the 3 options considered this is the cheapest selection.
It is also the medium size considered.    

######Option 3 - SOMO-II Audio Sound Module 
The SOMO-II Sound module has higher memory capacity and it slightly smaller than this   
selection, however it does cost considerably more and is only available from Australia    
so shipping time is a big concern here.    
 
######Option 4 - ILI9340
Using the SD Card slot on the TFT display board would reduce the surface mounts   
needed on the bow and less components. However it was decided not to go with   
this option because it would require 2 people prototyping on the same component   
and might disrupt the display functions that are included in the visual block.   

##**Amplifier**
![Amp](http://i.imgur.com/bitR5v9.jpg "Amplifier")   
Picture: https://cdn.shopify.com/s/files/1/0953/5270/products/02761731_00_024b2b0e-5e80-459a-a417-56fd2bc37b2f_grande.jpeg?v=1446834572     
Datasheet: [LM386N](http://www.ti.com/lit/ds/symlink/lm386.pdf)  
####**Amplifier Summary**
|       Brand      |   Model  | Size (in) | Min Voltage Supply (V) | Preconfigured? | Price |
|:----------------:|:--------:|:---------:|:----------------------:|----------------|:-----:|
| Texas Instruments| LM386N   |   0.3x0.4 | 4                      | No             | $1.99 |
| Fairchild        | LM358N   |   0.3x0.4 | 3                      | No             | $0.48 | 
| Adafruit         | PAM8302A |   0.6x0.9 | 3                      | Yes            | $3.95 | 
| Burr-Brown       | OPA134   | 1.6x2.6   | 5                      | No             | $2.94 | 

######Option 1 - LM386N Low Voltage Audio Amplifier
A different amplifier chip was also selected during the prototyping phase. The   
original selection was the LM358N Op-Amp, but it produced a lot of static feedback   
during testing. The LM386 chip provided much cleaner audio and still allowed Michael   
to be creative when creating his own amplifier board.   

######Option 2 - LM358N
The second choice is the LM358N Op-amp. The team has experience using this chip    
in Experimental Methods. It also has a minimum voltage supply of 3V which is in     
the range as the team is anticipating using a voltage supply of 5V.     

######Option 3 - PAM8302A
Option 2 is an amplifier board that holds a PAM8302A chip that is already pre-built and   
would not show engineering improvement and modification. This board also takes up a    
lot of space on the outside of the bow with having to make close connections direct to    
the speaker.    

######Option 4 - OPA134
The OPA134 High Performance Op-Amp would be ideal for operation as it would   
produce clear amplification with minimal distortion. However, the minimum   
voltage input for this op-amp is 5V which is our maximum ideal voltage.   
This means the amplifier is geared towards higher voltage projects so this   
selection was not used.   

##**Speaker** 
![Speaker](http://i.imgur.com/2v4soE2.png "Speaker")   
Picture: http://www.mouser.com/images/puiaudio/lrg/as01508mr-r_spl.jpg   
Datasheet: [AS01508MR-R](http://www.mouser.com/ds/2/334/AS01508MR-R-17390.pdf)
####**Speaker Summary**
|    Brand   |    Model    | Diameter (in) | Impedance (Ω) | Power Rating (W) | Freq. Range (Hz) | Price |     Casing    |
|:----------:|:-----------:|:-------------:|:-------------:|------------------|------------------|:-----:|:-------------:|
| PUI Audio  | AS01508MR-R |          0.59 |             8 |              1.2 |        900-12000 | $4.15 | Self-Enclosed |
| Adafruit   | PAM8302A    |           1.1 |             8 |              0.2 |         F0-11000 | $1.85 | Hard Plastic  |
| Cover Industrial | Dynamic Speaker      |           1.5 |             8 |             0.25 |        440-20000 | $1.75 | None          |

######Option 1 - AS01508MR-R
The first choice speaker selection is the semi-enclosed  0.59" speaker from mouser.com.    
This speaker is the highest cost for the 3 options considered but has the smallest space    
and optimal range of frequency. This speaker has a frequency of 900Hz to 12kHz.    
For the speaker selection, the team wants to have a speaker that can have optimal   
output when adding in the amplifier component. When the bow is drawn and released at   
different strengths the audio must be varied so in order to select the best speaker the    
team would like a small speaker with the ability to not diffuse with the amplification.    
Another component of this selection is choosing a speaker that is already in some form    
of case. This speaker has a flush case that can be mounted to the bow. If the speaker   
option for the non-enclosed 1.5" from Adafruit is used then a 3D printed case would have    
to be made so that it could be mounted to the bow. This option also has the highest    
power rating so in the event of a power surge or malfunction this should prevent    
the speaker from frying.    

######Option 2 - PAM8302A
The 1.1" fully enclosed speaker is a larger size speaker with optimal frequency output    
ranges. It also provides a shell that would eliminate having to make a case housing for    
the speaker. However, this speaker has 2 long stem prongs on the bottom that are   
geared towards breadboard placement which makes it difficult to mount.  

######Option 3 - Dynamic Speaker
This is the largest speaker selection. By using a larger speaker it    
could make it more predominant on the bow and was intended to give more output.    
However, it has the same power rating as option 2 and a smaller frequency    
range. The casing for this size would also make it difficult to find placement   
on the face of the bow.   