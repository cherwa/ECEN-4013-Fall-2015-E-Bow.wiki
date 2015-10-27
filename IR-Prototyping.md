## **IR Prototyping**
Nick Ritchie completed the prototyping for the IR hardware and software. The hardware used was the same as researched earlier.   

####**Block Diagram and Schematics**
![Imgur](http://i.imgur.com/5fwI38t.jpg)   
© Nick Ritchie 2015   

####**Hardware Inputs**
|  Input Name | Description of Signal |
|:-----------:|:---------------------:|
| Hit Button  | Digital High          |
| Heal Button | Digital High          |
| Stun Button | Digital High          |
| Receiver    | Packet Receiver       |   

####**Software Functions**
| Function Name | Description of Expected Outputs to Function |
|:-------------:|:-------------------------------------------:|
| Hit           | Hit packet                                  |
| Heal          | Heal packet                                 |
| Stun          | Stun packet                                 |
| Emitter       | All packets at 56 kHz                       |   

####**Prototype Software Flowchart**
![Imgur](http://i.imgur.com/gvpHIXz.jpg)   
© Nick Ritchie 2015    

####**Prototyping Pictures**
![Imgur](http://i.imgur.com/yl3ud36.jpg)   
![Imgur](http://i.imgur.com/pXJYvWX.jpg)   
The dark LED is the long range emitter, controlled by the IR software that emits a 56 kHz signal. The black square with 3 pins is the IR receiver, which is programmed to receive 56 kHz stun, damage, and heal packets.
####**Prototype Testing Outputs**