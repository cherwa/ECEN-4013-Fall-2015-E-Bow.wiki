## **Microcontroller Prototyping**

##**Microcontroller Hardware**
Nick Ritchie created a microcontroller with a 16 MHz external oscillator. He added sockets to the digital and ADC pins for other team members to test their code. He also added pins connected to the programming pins in order to load the chip, and he added a button connected to the reset pin in order to easily reset the chip when needed.   


##**Main Loop**
Katie Hobble created the prototype main loop and main program using C in Atmel Studio 6.2. The code was loaded using a USB tiny to the microcontroller board created above.
####**Block Diagram**
![Imgur](http://i.imgur.com/nPwvBmg.png)   
####**Software Functions**
|     Function Name    |                                                                                                                                                                                                       Description                                                                                                                                                                                                       | Input Parameters | Return Value |
|:--------------------:|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|------------------|--------------|
| main                 | Calls the init() function then calls the mainLoop() function to enter the main infinite loop of the program                                                                                                                                                                                                                                                                                                             | None             | 0            |
| init                 | Initializes all global variables, I/O pins, and the timer0 overflow interrupt                                                                                                                                                                                                                                                                                                                                           | None             |  n/a         |
| mainLoop             | Creates an infinite loop that first checks to see if mana is above zero, then if it is not it calls coolDownMode(), otherwise it polls the bowKnocked method to check for user input. If bowKnocked is TRUE, get the drawStrength in a local uint8_t by calling drawStrength(), and calls sendIR() using the drawStrength variable.a                                                                                    | None             | n/a          |
| ISR(TIMER0_OVF_vect) | Triggers when 8-bit timer0 reaches 256,Checks to see if mana can be increased if manaCount is at the appropriate value (MANA_INCREASE) and if mana is not at its full value (MAX_MANA). If both those conditions are true, then it increases mana by 1 and resets the manaCount variable. Otherwise, if mana is not at its maximum value and manaCount has not reached the increase value, it increases manaCount by 1. | None             | n/a          |
| coolDownMode         | Creates a loop that checks to see if mana is at the minimum value needed to exit cool down mode (MIN_MANA). If it is, the loop exits and the method is finished. It does not need to do anything inside the loop because the overflow ISR will automatically replenish mana.                                                                                                                                            | None             | n/a          |

####**Software Inputs**
| Input Name | Description of Signal | Expected Range |
|:--------------------:|:--------------------------------------------------------------------------------------------------------------------------------------------------:|----------------|
| BOOL bowKnocked() | Boolean signal from bowKnocked() method polled in the main loop. This indicates whether or not the user has indicated the bow | TRUE or FALSE |
| uint8_t drawStrength | An integer value that represents the strength of the user’s draw back when the arrow is fired. This is sent from the measureDrawStrength() method. | 0-4 |   

####**Software Outputs**
| Input Name | Description of Signal | Expected Range |
|:--------------------:|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|----------------|
| uint8_t drawStrength | A local variable set by the measureDrawStrength() method (an input to the block). It is an integer representation of the user’s draw strength when the bow is fired. This is sent to the sendIR method. | 0-4 |  

####**Testing the Inputs**
|                             User Input                             |                                                                                                     Expected Output                                                                                                    |
|:------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1. Power on the microcontroller                                    | 1. Green LED is on (mana is full)                                                                                                                                                                                      |
| 2. Press the button once (bow knocking and firing)                 | 1. Red LED stays on for 1 second (indicates sendIR received a value for drawStrength)    2. Green LED blinks 3 times with a 3 second gap between blinks (mana is replenishing)    3. Green LED stays on (mana is full) |
| 3. Repeatedly press button (new press each time red LED turns off) | 1. Yellow LED turns on (cool down mode is starting)    2.Green LED blinks 3 times with a 3 second gap between blinks (mana is replenishing)    3. Yellow LED turns off (cool down mode is complete)                    |
####**Test Point Descriptions**
| T.P. Name | Description of Signal and Measurement Descriptions | Range of Values |
|:----------:|:--------------------------------------------------------------------------------:|:-----------------:|
| Green LED | Flashes when mana is increases. Stays on when mana is full. | On, Flashing, Off |
| Red LED | Indicates bow knock, measure draw strength, and send IR methods are being called | On, Off |
| Yellow LED | Indicates cool down mode method has been called | On, Off |
| Button | Used to indicate user is knocking bow | N/a |
####**Debug Locations**
| Debug Location | Description of Signal and Debug Statement Method | Expected Outputs |
|:-----------------------------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------:|:-----------------------------------------------------------------------------:|
| BOOL bowKnocked() | Dummy method that checks to see if button has been pressed by user. Turns on red LED if button is pressed, returns TRUE. Otherwise, returns FALSE. | TRUE or FALSE Red LED on |
| uint8_t measureDrawStrength() | Delays program for 1 second to simulate user drawing back and firing bow, then returns arbitrary value for the draw strength | 5 (uint8_t) |
| void sendIR(uint8_t strength) | Turns off red LED to indicate an arrow was fired, decreases mana by 3 or sets it to 0 based on its value, and turns off green LED to indicate mana is no longer full | Red LED off |
| ISR(TIMER0_OVF_vect) | Flashes green LED when mana is increased (every 3 seconds). If mana is full, it turns on the green LED (mana == MAX_MANA). | Green LED flash: mana increase Green LED on: mana full |
| void coolDownMode() | When coolDownMode is entered, turns on yellow LED. When coolDownMode is complete, turns off yellow LED. | Yellow LED on: cool down mode entered Yellow LED off: cool down mode complete |

####**Prototype Software Flowcharts**
#####Test Points are Labeled:
![Imgur](http://i.imgur.com/k6DskcR.png)   
![Imgur](http://i.imgur.com/rdRy2NW.png)   
![Imgur](http://i.imgur.com/64CrKZb.png)   
![Imgur](http://i.imgur.com/WT0O4i3.png)   
![Imgur](http://i.imgur.com/ZdhyEMt.png)   
![Imgur](http://i.imgur.com/hQvUuUi.png)   

####**Prototype Pictures**
![Imgur](http://i.imgur.com/sBakUQV.png?1)   
Initial Startup, the green LED is on constantly because mana is full.   
![uC3](http://i.imgur.com/hRJN4oV.jpg?1)   
The button was pressed, so the red LED lights up to indicate arrow being knocked and fired. Green LED stays on during this and turns off once the arrow is fired (red LED off) because mana is no longer full.   
![uC1](http://i.imgur.com/CRR5ZYkh.jpg)   
Once the arrow has been fired a certain amount of times, mana will reach zero, and the main program will enter cool down mode, which is shown above with the yellow LED being lit.   