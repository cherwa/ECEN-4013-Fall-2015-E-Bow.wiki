# **Microcontroller**

## **Specs**

## **Block Diagram**

## **Comparison Table**

# **Main Loop**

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

### *main()*
![main](http://i.imgur.com/NEX8kl9.png)

### *init()*
![init](http://i.imgur.com/jw59nH4.png)

### *ISR(TIMER0_OVF_vect)*
![ISR](http://i.imgur.com/WMRYmFE.png)

### *mainLoop()*
![mainLoop](http://i.imgur.com/wUVUrXD.png)

### *coolDownMode()*
![coolDownMode](http://i.imgur.com/QjA0xWj.png)

