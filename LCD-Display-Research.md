## **LCD Display Research**
![LCD](http://i.imgur.com/YLhCfsS.png "LCD Display")    
Picture: https://www.adafruit.com/images/970x728/1480-00.jpg   
Datasheet: [ILI9340](http://www.displaytech-us.com/sites/default/files/driver-ic-data-sheet/Ilitek-ILI9340.pdf)
####**Visual Requirements**
>Visual Indication   
>- The E-bow should indicate its own health   
>- The system must indicate when an arrow is ready to fire   
>- The System must indicate the strength of each attack as the bow is drawn, and briefly after an   
> attack is sent   
>- It must also indicate when it is in cool down   

####LCD Display Summary
|  Brand |  Model  | Size (in) |          Display         |  Price |
|:------:|:-------:|:---------:|:------------------------:|:------:|
| ILITEK | ILI9340 |       2.2 | 320x240 RGB              | $24.95 |
| ILITEK | ILI9341 |       2.8 | 240x320 RGB Touch Screen | $29.95 |   

######Option 1 - ILI9340
The first choice LCD display is the ILI9340 which is a 2.2” TFT 18 bit  
display with an SD card slot. This will likely be displayed vertically above the handle of    
the bow and face the user. I choose this LCD primarily because it has a nice display and    
it can be easily interfaced with the atmega328 using 4 wire SPI, or 6 wire if you want to    
use the SD card slot to display images.    

######Option 2 - ILI9341
The secondary LCD display is a similar option as above but with a touchscreen. Because 
There is no use for a touchscreen and  would require many more pins on the microcontroller.  

####LCD Display Logic
![LCD](http://i.imgur.com/2pqPvCm.png "LCD Display Flowchart")  
