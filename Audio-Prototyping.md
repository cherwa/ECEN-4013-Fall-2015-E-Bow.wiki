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

###**Prototype Changes**
None of the components used were selected in research. After attempting to prototype with all of the first options from research, Micheal found that the speaker was not loud enough, the amplifier created static and distorted noise, and the SD Card Reader was not functioning properly with the microcontroller.    
   
####Prototype Audio Decoder
![Board](http://www.adafruit.com/images/970x728/2342-00.jpg "Audio Decoder")   
Picture: http://www.adafruit.com/images/970x728/2342-00.jpg  
Datasheet: [Audio FX Sound Board (See Description)](http://www.adafruit.com/products/2342?gclid=Cj0KEQiA4eqyBRDUh7Omv9vCtsoBEiQAspfs8gv40PxmeXxm-5M3e5hvL5f8_iHMpnfnyaX7FPVPPmwaAjs-8P8HAQ)
#####Summary
|    Brand   |             Model            |    Size (in)   | Memory |  Price |
|:----------:|:----------------------------:|:--------------:|:-----------:|:------:|
| Adafruit   | Audio FX Sound Board |         1.9x0.85| 2 MB Flash      | $19.95 |
   
After prototyping with several different attempts with the audio SD breakout board from Adafruit a 
different audio board had to be selected. The audio files could be read from the reader, however when 
interfacing with the power of the main microcontroller unit of the E-Bow, the audio was unable to be 
amplified with the built in speaker. With not enough shipping time to order the SOMO-II, and 
complications with interfacing with the LCD display memory card slot, the team elected to go with a 
different audio board that did not require an SD card. The audio that the E-Bow uses is very limited and 
short so the implication of using an audio FX board from Adafruit limits the component uses and works 
to the advantage of integrating code to match the final layout of the main loop of the E-Bow. 
Prototyping with the new audio board was 100% successful upon testing for prototyping and cleans up 
the amount of code that must be used for integration.

####Prototype Amplifier
![Board](http://sigma.octopart.com/9964374/image/National-Semiconductor-LM386N-1/NOPB.jpg "Amplifier")      
Picture: http://sigma.octopart.com/9964374/image/National-Semiconductor-LM386N-1/NOPB.jpg 
Datasheet: [LM386N]http://www.mouser.com/ds/2/405/lm386-453073.pdf)   
#####Summary
|       Brand       |   Model  | Size (in) | Min Voltage Supply (V) | Preconfigured? | Price |
|:-----------------:|:--------:|:---------:|:----------------------:|----------------|:-----:|
| Texas Instruments | LM386N   |   0.3x0.4 | 4                      | No             | $1.99 | 
  
After creating multiple stage amplifiers and components, a different selection of audio amplifier chip 
was selected. The original LM358N chip produced a lot of static feedback when being used in the 
prototyping phase. Through testing, an LM386 low voltage audio amplifier chip was implemented and 
the audio was much cleaner and provided a better sound quality than that of the LM358. The team 
elected not to use a pre-built amplification chip in order to limit space and use more team creativity to 
get the desired set gain for the E-Bow audio amplification.

####Prototype Speaker
![Imgur](http://media.digikey.com/photos/CUI%20Photos/GF0501,GF0571,GF0573,GF0661,GF0701,GF0771,GF0922_sml.jpg "Speaker")   
Picture: http://media.digikey.com/photos/CUI%20Photos/GF0501,GF0571,GF0573,GF0661,GF0701,GF0771,GF0922_sml.jpg    
Datasheet: [GF0501-ND](http://www.cui.com/product/resource/gf0501.pdf)   

#####Summary
| Brand | Model | Diameter (in) | Impedance (Ω) | Power Rating (W) | Freq. Range (Hz) | Price | Casing |
|:--------:|:---------:|:-------------:|:-------------:|:----------------:|:----------------:|:-----:|:------:|
| CUI Inc. | GF0501-ND | 2 | 8 | 0.5 | 450-5900 | $4.47 | None |   
   
Once the audio amplifier was built, the team went through multiple stages of testing with the speakers 
provided. The first selection was using the small 15mm circular speaker (Option A). The speaker 
provided very good quality when implementing the louder start up sounds, however when trying to use 
varying ranges of drawback audio, there was not enough range for the standard user to notice a change 
in the audio. The team then attempted to use the 1.5" plastic speaker and noticed the same occurrence. 
With such limited space the team really wanted to limit the size of surface components but then tried 
testing with the 2" larger speaker and were satisfied with the results. The large surface area on the 
bottom of the speaker also makes it easier for mounting for final integration of the bow.

####**Prototype Schematic**
![Imgur](http://i.imgur.com/f5CTgNh.jpg)
####**Prototype Ultiboard**
![Imgur](http://i.imgur.com/fdKkakS.jpg)   
####**Prototype Software Flowchart**   
![Imgur](http://i.imgur.com/1J6zm49.png)     
####**Prototyping Pictures**
![Imgur](http://i.imgur.com/fu7mk6L.jpg)   
The breadboarded audio system.    
![Imgur](http://i.imgur.com/aA0AuVs.jpg)   
The audio system soldered to a milled board   

####**Prototype Testing Outputs**
The program was tested using UART to communicate with the microcontroller in order to control what sound is played.