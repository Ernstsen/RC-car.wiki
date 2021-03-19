# Mini Car

The mini-car is a proof of concept for the framework, and is simple in its structure.

## Component list

List of major components.

- [Propeller Activity Board WX](https://www.parallax.com/product/propeller-activity-board-wx/) for controls
- [4WD robot car chassis - seeed studio](https://www.seeedstudio.com/4WD-Smart-Robot-Car-4-wheel-2-Layer-Chassis-Kit-p-4109.html)
  chassis and dc motors
- [2 Channel SPDT Relay](https://www.seeedstudio.com/Grove-2-Channel-SPDT-Relay.html) power control for the motors

## Setup

The project is called ``MiniCar`` and is found in the ``PropellerBoard`` folder.

The board is connected to a 9V battery to power the motor pins, which are used in controlling the DC motors powering the
build.

The 2-channel relay is used in controlling what motors are on and off. Sig pins on the relay is connected to
controllable pins on the board, while the motors are connected to always-on powered pins on the board, normally used for
motor control.

The motors are connected in serial, with the two motors on the left side connected to the relay controlled by pin 12,
and the right ones to the one controlled by pin 13.

