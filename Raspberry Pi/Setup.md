# Setting up the Raspberry Pi

This page will act as a guide in setting up the Raspberry Pi for usage in controlling the vehicle

## Operating System

The OS used is [Raspberry Pi OS](https://www.raspberrypi.org/software/), which is loaded unto a SD card, which is then
inserted into the Raspberry PI.

## Case and Camera

Start by placing the Raspberry Pi in its case, and mount the camera in the wanted position. For the Raspberry Pi Zero,
this will often be inside the case.

**NOTE:** Make sure the camera and RPI are disconnected from power when connecting/disconnecting, or you risk damaging
the camera

## Configuration

Go to _Menu/PreferencesRaspberry Pi Configuration_ and enabled the interfaces ``ssh`` and ``Camera``. This will require
a restart.

### Testing the Camera

To test the camera execute ``raspistill -o test.jpg`` from the terminal, and check the image produced.

## Starting the application

From the RPI run ``ifconfig`` and remember the ``inet`` address from the wireless network.

From a desktop with the repository, go to the root folder, and move the ``RaspberryPi`` folder to the RPI with the
command

``scp -r RaspberryPi/ {UserName}@{RPI Address}:/home/{UserName}/Desktop/``

**NOTE:** if changes needs to be made to ``vehicle_application.py``, it's easier to make them before this step.

Go to the folder on the RPI and run ``python3 vehicle_application.py``.

Now configure the GUI on the computer used for remote control, and have it connect.

You are now able to control your vehicle remotely, as long as the RPI does not leave the local network.

## Errors or corrections

If this guide should contain errors or inaccuracies, feel free to create an issue, or a pull-request
