Boot time ends when Run time begins.

Goals:
* Don't solve problems we don't have (speed, collisions, failed transmissions) 
* Keep Edge code simple in favour of complex Zorg code.
* Keep boot code simple if Iris can handle it (example: map update)
* Zorg only sends Edge what is needed. 

Boot sequence: (I expect to print('State 1,2,3...') or light up some LEDs as each state is entered, so we can see where it got stuck.)

* State 0: 
  * Micro python 
  * boot.py
* State 1: 
  * Hello Zorg, I am here.
  * Wait for Zorg.
* State 2:
  * Message from zorg: Who are you?
  * Reply: I am ff-00-00-ff
  * Wait for Zorg.
* State 3:
  * Message from Zorg: ff-00-00-ff is number 6.
  * if I am ff-00-00-ff store 6 else loop 
  * Tell Zorg: I am Groot.  (Model number.  Board name will be assigned by Zorg)
* State 4:
  * Create empty map
  * Load and initialize driver.

Booting is complete, run Iris.

Notes:

When Iris starts, the map is empty, so nothing will happen.  This is a valid state.  Incoming messages will be ignored, Iris will not call driver code to check for events, so nothing will happen there either.  The only thing Iris will be doing is waiting for messages, or checking Inner Edge events (check for the Inner Edge button press?)

Commissioning: I think this can be done without Edge code devoted to it.   There is Iris code that checks for a button and sends a message to Zorg.  Zorg may be in the Commissioning phase of bringing up the system, but Edge is happy being an Edge, it will tell Zorg about the button regardless of if Zorg asked for it.

Calibration: Zorg can give Edge a map that is only relevant for initialization and dialing in thresholds. Zorg knows this is special, Leaf just keeps on Leafing. 

When Zorg gets around to sending 'final' map updates, then items will be added to the map Iris will have something useful to do.  'Final' is never final as maybe Zorg will send more updates later as Zorg will do whatever Zorg wants to.

Solutions to problems we don't have:
* Flood at start: use mac to seed a progressive delay.  Wait for no (boot) messages at start of sate 1.
* re-commissioning, re-calibration, Edge is replaced:  I think Zorg can handle this without any more Edge code.


