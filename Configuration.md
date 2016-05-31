You can adjust some of how the program runs through the vispecs.cfg file that needs to be copied to the home directory on installation.

This file is used to determine variables both in installation and when the program is running so I would not really recommend changing it after you've installed vispecs on the pi. It would just make things messy.

####Sections
vispecs.cfg is split into two sections for easy editing (and because sections are required by [SafeConfigParser](https://docs.python.org/2/library/configparser.html))

#####FTP
1. **ftp-server**: The domain name or IP of the ftp server that images and spectrometer data will be sent to
2. **ftp-username**: The username to be used to log in (currently only anonymous login is used, this does nothing)
3. **ftp-password**: The password to be used to log in (currently only anonymous login is used, this does nothing)
4. **ftp-directory**: The directory on the server in which to put files (cd to this directory is done after connecting)

#####Storage
1. **external**: The name of the directory that the USB will be automatically mounted to.
