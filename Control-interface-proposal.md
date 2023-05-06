## Motivation:
Due to the fact that controller support multiple control modes and know limits of them, it's preferred to communicate with controller by sending raw joystick data.


## New steering commands:

### Joystick:
* "j:X1,Y1,X2,Y2"

where:
* X1 - left knob horizontally
* Y1 - left knob vertically
* X2 - right knob horizontally
* Y2 - right knob vertically

For Hotas X X1,Y1,X2,Y2 are 5, 2(inv), 0, 1(inv)

X1,Y1,X2,Y2 should be integer in range [0,1024]. 512 is center, 0 is max left/down, 1024 is max right/up, 10 bit resolution, dead zone is not included.

### Control:

* "c:exit" - exit controller, controller will shut down simulation before exit.

### Mode:

* "m:none" - controller disabled
* "m:angle" - Angle mode, knob control drone angles
* "m:acro" - Acro(bates) mode, knobs control raw throttle, and angular velocities
* "m:pos" - Positional mode, knobs incremetally change ordered XYZ position and yaw (Full stabilization with GPS, not implemented yet!!!)


