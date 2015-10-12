## **LCD Display Research**

####**Visual Requirements**
>Visual Indication   
> 2.1. The E-bow should indicate its own health   
> 2.2. The system must indicate when an arrow is ready to fire   
> 2.3. The System must indicate the strength of each attack as the bow is drawn, and briefly after an   
> attack is sent   
> 2.4. It must also indicate when it is in cool down   

####LCD Display Summary


######Option 1
The first choice LCD display is the ILI9340 which is a 2.2” TFT 18 bit  
display with an SD card slot. This will likely be displayed vertically above the handle of    
the bow and face the user. I choose this LCD primarily because it has a nice display and    
it can be easily interfaced with the atmega328 using 4 wire SPI, or 6 wire if you want to    
use the SD card slot to display images.    

######Option 2
The secondary LCD display is a similar option as above but with a touchscreen. Because 
There is no use for a touchscreen and  would require many more pins on the microcontroller.  

####LCD Display Logic
![LCD](http://i.imgur.com/2pqPvCm.png "LCD Display Flowchart")  
