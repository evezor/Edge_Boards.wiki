Currently ordered by ... Conceptual hierarchy - High level stuff a the top, lower at the bottom.  We may or may not want to alphabetize later.   

Terms:

Edge board: the boards other than the bus controller.  

* Inner Edge: the parts of an Edge board that is the same for all Edge boards.  everything on the xyz board: mpu, canbus, 2 status leds.
* Outer Edge: the parts of an Edge board that connect to the real world.

Subscription list: list of messages an Edge is listening for, and the function to call when the message comes in.

Parameters Table:  key:values that sit in memory that 'everything' has access to.  everything is the driver and other nodes on the bus via Iris. 

Device Config: The config for a Device.  wat?  I think this is part of the Parameters Table?  does this part need a name?

Listener config: Tacos.  I forget.  this might mean something.

﻿System: a bunch of boards and configured,  hooked up and working.  

Event Detector: the driver function that monitors hardware and decides if something happened.  switch changed state, analog value crossed a threshold (likely stored in the Parameters Table.)  a timer times out.   the driver has code to watch for these changes.  Iris flips between this code and watching for messages.

Action: an Edge does something.  high level: a driver function is called.  lower level: a pin goes high, a relay fires, a motor controller controls a motor, an LED lights, a speaker beeps. 

Map: The pairings of Event Detectors to Actions.   Each Edge gets what is relevant to it.

Board references:
* Guid: unique id across all boards
* Model number: Same value for all of the boards that are the same electronics.  There should be about 150 of these.  Short and human  readable, like Switch, Actuator, Temperature, Weather (collection of sensors on one board), Smoke Alarm (sensor and beeper), Beeper,  
* CanID: number assigned to a guid for canbus protocol communication. 
* Name: unique across the system.  Human puts it into the IDE/json to reference a specific board in the collective.  

Commission: the process of associating individual boards to their names defined in the map.  Some sort of process where a human tells the system what board is what.  cutting and pasting guids maybe later use the LEDs and the GUI.  

Manifest: info about the board.  What it is. Maybe just a Model number, maybe also a description, version, manufacture.  It is used to help build the map by providing an inventory list to the IDE, and later to provision.  Lives on the Inner Edge, Identifies the Outer Edge.  List of functions Iris could call to detect Events.

When various parts of the system are built:
* Design time: what we are doing now. (unless we want to use this for IDE time.)
* IDE time: when a human is using the IDE to craft the configuration. (or a text editor to type up config files)
* Inventory time: defining the set of guids/models that will make up a system.
* Commissioning or Commission time: when a human is helping the system figure out what is what (matching inventory to the Map items)
* Boot time: When a board is turned on or reset, the process until it functional.
* Run time: once it is functional.

Iris:  the code that runs once the Edge is booted.  It sends messages when Events happen, receives a message to make something happen.  Iris uses the board's part of the Map to know what to do.

Driver: the code that interfaces Iris with the Outer Edge hardware specific to that board. (the CANbus driver is not part of the driver.)

Zorg: the bus controller (and bridge?)

Bus controller: the 1 device/process that assign ID's to leafs, distributes the map.    calls shut down if missing critical heartbeats.

Bridge: the non CANbus part of the Zorg that provides an inventory of edges and gets the MAP. maybe can pass CANbus commands to/from the bus.

New:

**Introduced 10-7-20**

Operators: Computational functions that can be created in the IDE and run on edge devices
* Generic variable storage
* Arithmetic Operators:  +,-,/,*,%
* Comparison Operators:  ==, >, <, etc.
* Boolean Operators: !, &&, || 
* Timer: (the functions formerly known as microwave or alarm clock)
* Punch_card: A timestamp so we can say how long it has been since that function was called


Public Access List: # can.setfilter(1, CANLIST16, 1, (384+thisID, 255, 383, 511)) #This CMD channel and Public Access List

more new:

Board states: The good, bad, ugly.

* Junk: there is no fixing this, it is e-waste.
* Hard Brick: needs additional hardware hooked to pads (like usb via pogo pins.)
* Soft Brick: needs Reset to Factory Defaults
* Frozen: not responding to bus reset, needs Hard Reset (reset pin or power cycle)
* Stuck: Some mystery state where a reset message from the buss will get it back to happy state.
* Happy: Running though the forest chasing pray. 
* New: Done with manufacturing, ready to be delivered.
* Floating in the birth canal: it isn't ready yet. This is a mouthful, find something shorter.  No eating 1/2 baked omelettes. 

 