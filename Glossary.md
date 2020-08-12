Currently ordered by ... Conceptual hierarchy - High level stuff a the top, lower at the bottom.  We may or may not want to alphabetize later.   

"foo" is my placeholder for "I have no idea what word we should use here, but here it is in a sentence." 

Terms:

Scheduler: Something in Andrew's head.   It might be good to know what he is thinking when this word comes out.

Pinks: how you know who owns a car.

Broadcast Agent: they guy you pay if you want your song played on the radio.

Transcript: all the stuff we say in a meeting.

Board Guide: The sales rep that walks a new customer though the maze, trying not to fall asleep.

Subscription list: Something that is made from line noise and maybe sent to subversive Edges planing a coup. 

Parameters Table: Secret code for Deceleration of Independence. 

Device Config: The config for a Device.

Device: De thing that holds de board so you can solder de components to it.

Listener config: Tacos.




﻿system/collective/something: a bunch of boards and configured,  hooked up and working.  The goal of all this.

Map: the configuration data that maps foo to function calls on some board. (Previously called the dictionary.)

foo: the butterfly that causes butterfly messages to be sent. (either over the bus or locally).  event?  trigger? self fulfillment.

butterfly message: the point of all this.  What the IDE defines, not the heart beat and map deployment.

Event or trigger?: What causes messages to be sent.  example: state change of a switch,  some analogish value crosses a threshold, a timer sends a value every second.   the driver has code to watch for these changes.  Iris flips between this code and watching for messages.

Action: an Edge does something.  high level: a driver function is called.  lower level: a pin goes high, a relay fires, a motor controller controls a motor, an LED lights, a speaker beeps. 

Board guid: unique id across all boards
Board part number: Same value for all of the boards that are the same electronics.  There should be about 150 of these.  Short and human readable, like Switch, Actuator, Temperature, Weather (collection of sensors on one board), Smoke Alarm (sensor and beeper), Beeper, 
Board ID: number assigned to a guid for canbus protocol communication. 
Board name: unique across the system.  Human puts it into the IDE/json to reference a specific board in the collective. 

Commission: the process of associating individual boards to their names defined in the map.  Some sort of process where a human tells the system what board is what.  “press the button on ”  

Manifest: info about the board.  What it is. Maybe just a part number, maybe also a description, version, manufacture.  It is used to help build the map by providing an inventory list to the IDE, and later to provision. 

Manifest: or maybe it is the current contents of the bus.  not sure how the bus has contents, maybe I don't know what contents or bus means. 


Design time: what we are doing now. (unless we want to use this for IDE time.)
IDE time: when a human is using the IDE to craft the configuration. (or a text editor to type up config files)
Inventory time: defining the set of boards that will make up a system.
Commissioning or Commission time: when a human is helping the system figure out what is what
Boot time: When a board is turned on or reset, the process until it functional.
Run time: once it is functional.

Iris
;  the code that sends messages when something happens, or receives a message and makes something happen.  Iris uses the Map to know what to do when butterflies flap.

Inner Edge: the parts of an Edge board that is the same for all Edge boards.
Outer Edge: the parts of an Edge board that give them purpose. 

Driver: the code that interfaces Iris with the Outer Edge hardware specific to that board. (the CANbus driver is not part of the driver.)

Zorg: the bus controller and bridge.

bus controller: the 1 device/process that assign ID's to leafs, push out the map.    shut down if missing heartbeats.

Bridge: the non CANbus part of the Zorg that provides an inventory of edges and gets the MAP. maybe can pass CANbus commands to/from the bus.

Edge: the boards other than the bus controller.  

