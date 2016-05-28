Just brief little bits of info about the various bits and pieces of the code.
The code is well commented, have a read through it if these explanations are too vague for you.

#####shutdowncheck.py
This script manages the GPIO pins the communicate the RaspberryPi state with the SleepyPi. It is run in the background by vispecs.sh

#####sense.py
This script manages the capture of images using the camera, and the capture of spectrum data from the spectrometer and packaging it into h5 files.

#####transfer.py
Manages the FTP connection and transferring of files to the server. Also manages transfer of files to the USB if it is mounted.

#####__init__.py
Main management script, this calls the various components of the other scripts, passing the right parameters to them. It is the part of the package called from vispecs.sh

#####vispecs.cfg
Configuration file that is used to set options like the ftp server address.

#####vispecs.sh
Shell script that sits in init.d and triggers the shutdowncheck and vispecs scripts on startup.

#####SleepyPiWakeup.ino
Code for the SleepyPi Arduino board. This sets an alarm to wakeup & turn on power for the RPi, working out when to do so using the attached RTC. Initially it sets an alarm for UTC 2AM (Australian/NSW Solar noon) based on time read from the RTC, and from then on every wakeup just schedules an alarm 24 hours in the future.


In addition, the purple button on the SleepyPi can be used to power up the RPi manually, and this will prevent the 5 minute power timeout from being enforced by the SleepyPi (Useful for maintenance). 
Using this (or the yellow reset button) will also trigger the 2AM alarm to be recalculated, so some time drift errors can be solved this way.