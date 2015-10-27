## **Audio Prototyping**

###**Block Diagram**
![Imgur](http://i.imgur.com/e3fBmnt.png)   

####**Software Functions**
| Function Name | Description of Expected Outputs to Function | Input Parameters | Return Values                 |
|:-------------:|:-------------------------------------------:|------------------|-------------------------------|
| 0             | Input 0 draw strength (knock)               | User char = 0    | Play knock.wav                |
| 1             | 1st draw strength range draw/release        | User char = 1    | Play dlow.wav Play rlow.eav   |
| 2             | 2nd draw strength range draw/release        | User char = 2    | Play dmed.wav Play rmed.wav   |
| 3             | 3rd draw strength range draw/release        | User char = 3    | Play dhigh.wav Play rhigh.wav |
| 4             | 4th draw strength range draw/release        | User char = 4    | Play dext.wav Play rext.wav   |
| c             | Cool down mode                              | User char = c    | Play cool.wav                 |
| d             | Damage mode                                 | User char = d    | Play damage.wav               |
####**Prototype Schematic**
![Imgur](http://i.imgur.com/6DhMnXG.png)
####**Prototype Software Flowchart**   
![Imgur](http://i.imgur.com/1J6zm49.png)   
####**Prototyping Pictures**
![AudioPrototype](http://i.imgur.com/U2oFkgDh.jpg)
Shown is the SD card breakout board from adafruit hooked up to a speaker (not the intended speaker selected in the research phase). The different speaker is because the team did not want the selected speaker to be blown during the prototype demonstration for the SD card reader.
####**Prototype Testing Outputs**
The program was tested using UART to communicate with the microcontroller in order to control what sound is played.