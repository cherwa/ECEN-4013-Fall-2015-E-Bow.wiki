## **LCD Display Prototyping**

####**Block Diagram**
![Imgur](http://i.imgur.com/sZMeg5F.png)   

####**Hardware Inputs**
| Input Name |    Description of Signal    | Expected Range |
|:----------:|:---------------------------:|----------------|
| SPI Data   | 6-wire serial communication | 0 – 3.3V       |
| Vin        | 3.3V supply                 | 3.3V           |   

####**Hardware Outputs**
| Output Name | Description of Signal | Expected Range |
|:-----------:|:---------------------:|----------------|
| Display     | SPI to LCD display    | 0 – 3.3V       |   

####**Software Functions**
|   Function Name   |               Description               | Input Parameters | Return Value  |
|:-----------------:|:---------------------------------------:|------------------|---------------|
| playDead()        | Screen for displaying health = 0(death) | Global variables | void          |
| damadgeRecieved() | Read Health and display it              | Global variables | void          |
| replinnishMana()  | Add to more mana and display it         | Global variables | void          |
| bowFired()        | Decrement mana and power and display    | Global variables | void          |
| bowDrawn()        | Display power variations                | Global variables | void          |
| initSetup()       | Basic setup of display on startup       | Global variables | Unsigned long |

####**Prototype Software Flowchart**
![Imgur](http://i.imgur.com/Dvxj4W8.png)
####**Prototyping Pictures**
![LCDPrototype](http://i.imgur.com/eDUR9bV.jpg?1)    
Shown is the LCD display with the option to decrease health via button press in order to demonstrate drawing and redrawing characters.   
####**Prototype Testing Outputs**
![Imgur](http://i.imgur.com/ooRXal2.png)   
This is the current draw of the LCD display over a span of 10 minutes.   