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