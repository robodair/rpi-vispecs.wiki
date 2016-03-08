To simplify the setup of vispecs I've created a python script to streamline the process. However some work is required first to make sure the raspian installation is ready for it.

#### Getting Raspian/Raspberry Pi Ready
1. [Download](https://www.raspberrypi.org/downloads/raspbian/) A fresh version of Raspian Lite   
 (This project is using Jessie Lite release 2016-02-09). 
 Write it to your SD. 
2. Fire up the pi and do the following:
 1. Update
 2. Expand the filesystem
 3. Enable auto-login at boot
 4. Disable wait for network at boot
 5. Set timezone
 6. Switch to correct keyboard layout (Generic 104key US ENGLISH)
 7. Enable camera
 8. Enable ssh login (You'll probably need this to administer the pi when deployed)
 9. Enable I2C
 10. Disable serial login/kernel messages (To avoid any funny business with the SleepyPi)
 11. Setup your pi on the wifi network of your choice. (Try using wicd-curses)
 12. Set the hostname of your pi to something memorable (This makes SSH'ing in much easier)

#### Installing Vispecs on the Pi
1. Copy the top-level vispecs folder and all it's contents to a usb
2. Insert the usb into the pi, and mount it.
3. Make sure the values in the [`vispecs.cfg`](https://github.com/alisdairrobertson/vispecs/wiki/Configuration/) configuration file are to your liking.
4. Navigate to the directory containing `install.py` and run it as the user it is being installed as. E.g. `python install.py`
5. Follow all the prompts to get all the bits and pieces in the right places. Your pi will need to be connected to the internet for this as things need to be downloaded. In addition, for wifi setup to succeed, the wifi interface needs to be plugged in.
6. Troubleshoot any errors that come up during installation
7. Shutdown the pi and wait for the SleepyPi to wake it up!


#### Writing the Arduino code to the SleepyPi
The SleepyPi is written like any ordinary Arduino from the Arduino IDE on a computer if you purchase their serial cable. However pulsing the reset pin low didn't seem to work 100% of the time from my macbook and I found the easiest sure-fire way to get code to load correctly to be to unplug and replug the cable into my laptop, an then immediately hit the load button.

You can either add the boards.txt entry for the SleepyPi available at SpellFoundry's site, or select the Arduino Fio board as a target if you're lazy.

#### Uninstallation
Easiest way to uninstall this is to wipe your SD and write a new image to it. It's a raspberry pi after all. I haven't made any uninstall functions.