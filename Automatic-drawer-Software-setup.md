## Drawer Setup :
The code relative to the drawer is identified in the XXXX.ino file. In this section the user MUST adjust the drawer_depth variable value based on his own drawer. We recommend to begin with a value under the one measured, and slightly increasing it after some tests.

## Normal usage :
The drawer will only open when it receives the instruction to open and if the reer switch in the back of the drawer detects a magnet (signifying that the drawer if closed).
Similarly, the drawer will only close if it is opened AND it has not been moved since its last opening operation.
If it has been moved, the user must close the drawer completely and send a reset request with the app.
With those constraints, the software protect the hardware from a request that could lead to the Dynamixel to force against a completely opened/closed drawer.