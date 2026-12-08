Device designed to allow for redundancy between CAN loops. Made for FRC.

### Features
This device can detect if there is a grounded / low voltage break in any CAN loop instantly and message failures during investigation.
The actions that can be taken are the following:
- Enable terminating resistor
- Swap to another CAN loop and kill upstream

### Control Theory
This device is designed to provide isolating redundency thus it will be used in multibles. Given the limited ability to differentiate between upstream and downstream failures, communicating over CAN is required. 
Given that the devices are rearranging their communication lines in real time, open communication and reducing the requirement for CAN transciever based investigation should be a priority.
To best isolate failures an outside in approach is taken (As terminating is the only non disruptive per loop action and cuts off the far end). 
When a CAN line fails the following behavior is taken:
- All CANWatch's ping eachother on all CAN loops
- If any CANWatch's are after the break then they do not send / don't have have their pings recieved and the closet to the effected will activates its terminating resistor
- If all CANWatch's exchange pings then the device closest to the terminating resistor, on the effected loop, activates its terminating resistor
- If CAN functionality restores: Issue fixed
- If not: deactive terminating resistor and move to the next closet (repeat until fixed)
- Any loops cut off by the new topology swap to the closest line that meets the following criteria:
    - Loop in functional
    - Loop doesn't have any swaps downstream
- If the swap will conflict with the loop used for CANWatch comms then the next closest functional loop is chosen by the device performing the swap

Pings are sent with priority decreasing from the outside in and isolated devices will ground their CAN loops and blink fault.

### LED Codes
| LED   | Meaning  |
|---|---|
| Solid   | Device is on and loop is okay |
| Short Blinks  | Loop has errored and is being reconfigured |
| 1 Long Blink  | Loop has been terminated here |
| 2 Long Blinks | Loop has been bridged |
| 2 Short Blinks | A loop has been bridged into this one |
