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
 12. Make sure wifi will start at boot without Ethernet [See here](http://raspberrypi.stackexchange.com/questions/13558/how-to-get-wi-fi-to-connect-on-boot)
 13. Set the hostname of your pi to something memorable (This makes SSH'ing in much easier)

##### Install the other projects!

Install [python-seabreeze ](https://github.com/ap--/python-seabreeze) (And install c-seabreeze. Make sure to copy the libseabreeze.so file to /usr/lib if python can't see it where it is in /usr/local/lib)

    sudo cp /usr/local/lib/libseabreeze.so /usr/lib/

The release I'm using can be obtained by:

    https://github.com/ap--/python-seabreeze/archive/python-seabreeze-v0.5.3.tar.gz
    tar -xf python-seabreeze-v0.5.3.tar.gz 
    cd python-seabreeze-python-seabreeze-v0.5.3/

Then follow [installation instructions](https://github.com/ap--/python-seabreeze/blob/master/docs/LINUX_INSTALL.md)

I also found running the following avoided not finding pyconfig.h when installing python-seabreeze

    sudo apt-get install python-dev

Follow the instructions at [SpellFoundry](http://spellfoundry.com/sleepy-pi/accessing-real-time-clock-raspberry-pi/) to get the RTC set up. Don't bother running the sync commands at startup, VISPECS code will do that.

For connecting your wifi there's a nice [guide on the raspberrypi site](https://www.raspberrypi.org/forums/viewtopic.php?f=28&t=44044).


#### Installing Vispecs on the Pi

Dependencies:

    sudo apt-get install python-pip python-h5py
    pip install --upgrade pip
    sudo pip install picamera

After installing dependencies:

Download and extract the project to the home directory, move to the folder

    cd ~/rpi-vispecs

Make the file tree directory for the flashdrive location (/mnt/flashdrive)

     sudo mkdir /mnt/flashdrive

Place the vispecs.sh file in /etc/profile.d/

    sudo cp vispecs.sh /etc/profile.d/

Make sure the values in the [`vispecs.cfg`](https://github.com/alisdairrobertson/vispecs/wiki/Configuration/) configuration file are to your liking.


Copy vispecs.cfg to the home directory of the user (this is where the module looks for it)

    cp vispecs.cfg ~

Run python setup.py install to install the vispecs module

    python setup.py install

Troubleshoot any errors that come up during installation


Shutdown the pi and wait for the SleepyPi to wake it up!


#### Writing the Arduino code to the SleepyPi
The SleepyPi is written like any ordinary Arduino from the Arduino IDE on a computer if you purchase their serial cable. However pulsing the reset pin low didn't seem to work 100% of the time from my macbook and I found the easiest sure-fire way to get code to load correctly to be to unplug and replug the cable into my laptop, an then immediately hit the load button.

Please note, as of 12/4/16 there are two arduino code versions in the repository. This is because the first (wakeUTCHOUR) exhibits a bug where the pi is only woken up once and then never again.
The workaround is the second piece of code, where the pi is periodically woken every day. This requires that the arduino be flashed with this code, or the reset button pressed, at the desired sample time, which will then wake the pi 24 hours later.

You can either add the boards.txt entry for the SleepyPi available at SpellFoundry's site, or select the Arduino Fio board as a target if you're lazy.

#### Uninstallation
Easiest way to uninstall this is to wipe your SD and write a new image to it. It's a raspberry pi after all. I haven't made any uninstall functions.