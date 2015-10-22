# **Microcontroller**
![uc](http://i.imgur.com/YgnVTgi.png)  
Picture:  https://en.wikipedia.org/wiki/ATmega328#/media/File:ATMEGA328P-PU.jpg   
Datasheet:  [ATMEGA328P](http://www.atmel.com/images/atmel-8271-8-bit-avr-microcontroller-atmega48a-48pa-88a-88pa-168a-168pa-328-328p_datasheet_complete.pdf)
#### **Microcontroller Summary**
|   Brand   |    Model   | Pin Count | Memory |
|:---------:|:----------:|:---------:|--------|
| Atmel     | ATMEGA328P |        28 |  32 kB |
| Fairchild | QSE133     |        32 |  16 kB |

######Final Decision
The first microcontroller was chosen because it has more memory than the second.  
The question arose of an Atmel chip vs a PIC chip, and the reason an Atmel chip   
was chosen was due to the idea of programming with available libraries.   
The pinout of the first option is shown below.   
![uc](http://i.imgur.com/QCShKcE.png)
http://2.bp.blogspot.com/-87NJwYnX5bA/U3co8YXcPtI/AAAAAAAAEWw/ppWxW4MycgM/s1600/23.PNG
# **Main Loop**
The microcontroller software will be programmed in Atmel Studio 6 using the C language.  
It will be compiled using the built-in avr_gcc.exe compiler, and will use the -Os flag   
to optimize the code for size. The size is the main concern of the software because it   
is the most limited factor of the microcontroller.  

## **Main Loop Requirements**
>Attacking   
>- The E-bow should be capable of rapid fire, but have a cool down if fired continuously for a short
amount of time. (similar to the plasma rifle in halo)    

 
## **Global Variables**
| Type    | Name      | Purpose                                                                                                                                                          |
|---------|-----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| uintX_t | mana      | Used to check if the bow needs to enter cooldown mode, is replenished via timer overflow interrupts, is decreased after firing IR.                               |
| uintX_t | manaCount | Checked in the timer overflow interrupt, once this is incremented to MANA_INCREASE constant, mana can be increased. Used to control time between mana increases. |
| uintX_t | health    | Used to check if the bow is destroyed or not, is decreased in external IR receive interrupt.                                                                     |

## **Global Constants**
| Type    | Name          | Purpose                                                                       |
|---------|---------------|-------------------------------------------------------------------------------|
| uintX_t | MANA_INCREASE | The number of timer overflow interrupts needed before mana can increase by 1. |
| uintX_t | MAX_MANA      | The maximum amount of mana the bow can have, mana will be initialized for     |
| uintX_t | MIN_MANA      | The minimum amount of mana needed to exit cool down mode                      |
| uintX_t | MAX_HEALTH    |                                                                               |
## **Flowcharts**

![main](http://i.imgur.com/NEX8kl9.png "Main")
![init](http://i.imgur.com/jw59nH4.png "Init")
![ISR](http://i.imgur.com/WMRYmFE.png "Mana ISR")
![mainLoop](http://i.imgur.com/wUVUrXD.png "Main Loop")
![coolDownMode](http://i.imgur.com/QjA0xWj.png "Cool Down")
