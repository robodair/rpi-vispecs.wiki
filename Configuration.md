You can adjust some of how the program runs through the vispecs.cfg file that needs to be copied to the home directory on installation.

This file is used to determine variables both in installation and when the program is running so I would not really recommend changing it after you've installed vispecs on the pi. It would just make things messy.

####Sections
vispecs.cfg is split into two sections for easy editing (and because sections are required by [SafeConfigParser](https://docs.python.org/2/library/configparser.html))

#####FTP
1. **ftp-server**: The domain name or IP of the ftp server that images and spectrometer data will be sent to
2. **ftp-username**: The username to be used to log in
3. **ftp-password**: The password to be used to log in
4. **ftp-directory**: The directory on the server in which to put files

#####Storage
2. **image-local**: The name of the directory within the user's home directory to store images in (if images need to be stored locally)
3. **spectrum-local**: The name of the directory within the user's home directory to store spectrum readings in (if readings need to be stored locally)
4. **external**: The name of the directory within the user's home directory that the USB will be automatically mounted to.
5. **image-external**: Name of directory on the USB to store images in
6. **spectrum-external**: Name of directory on the USB to store spectrums in
7. **sent-dir**: Name of sub-directory to store sent images and spectrums in wherever they may be