### 12-2:
**Zorg**
1. Status lights
    * wifi connected
    * ?? unknown
    * neopixel for something?
2. SD Card: who gets it? I'm running under the assumption that the esp32 will get the card.
3. Extra buttons? For now I've placed 2 buttons and want to know what functionality we would want from these and that info will lead to what chip these buttons will be connected 
4. What language for Zorg? C++ or upython?
5. James get spi between stm32 and esp32


**Servo Control:** I want to go with us delays and not do degrees or anything stupid like that. For one you get a finer resolution and us and degree/ radian.  If someone wants to speak in that range I think there could be some kind of modifier functions that can assist.
Additionally all this dictates that there is an undefined range for this and how do we want to go about setting *default values* or how do we want to allow for ranges outside of *safe* for all cases as this default is intentionally restrictive.  

**@Carl:** If I want to write you some notes about hardware quirks, where should I put them where you will read it? For instance the Servo Contoller or the encoder, if you try to read/write to them too fast they'll die.. I need to tell you this stuff somehow.

***


### 11-18:

How to pass floating point #s?
* Carl's answer was to send these like ranges.

***

### 11-11
Labeling inputs for default functionality.
* how do they work, can you remove default functionality
* Joe's answer was to hide the nodes when they're in default and to expose when checkbox is unchecked for specific usage.

hosting binary files:
* mp
* kicad artifacts: images, pdf, gerbers 

MVP:
* where are we on tokenizer/ IDE?
* when/ how to introduce operators?

manifest/driver
* is what Andrew has offered enough?
* _Carl/driver needs details on what is connected to the pins._ 
* _should we always expose this to the IDE/user, in addition to a higher level cooked version?  like the num pad matrix of switches._


Dave's neo ring for coasters.   can we get a pressure/weight sensor?  then we can make BoozeMon: put a bottle on it, if below a threshold, start flashing "replace me!"  also can get stats on how many shots came out of the bottle, which will narc on the bar tender if they are being generous.   Should I feel bad about this?    Neo's are probably the wrong thing for all of this.

