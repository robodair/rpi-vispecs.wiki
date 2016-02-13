###Configuration

You can adjust some of how the program runs through the vispecs.cfg file located in vispecs/vispecs/

This file is used to determine variables both in installation and when the program is running so I would not really recommend changing it after you've installed vispecs on the pi. It would just make things messy.

####Sections
vispecs.cfg is split into three sections for easy editing (and because sections are required by [SafeConfigParser](https://docs.python.org/2/library/configparser.html))

#####System
1. **wifi-ssid**: This is used when setting up the wifi SSID the pi will connect to
2. **wifi-key**: This is the key for your wifi network, if your network is open the value should be "open" (no quotations) otherwise the value should be prefixed by "s:". Example: "s:_yourkey_" where _yourkey_ is the key of your wifi network
3. **system-name**: Value the system name will be set to on installation.
4. **system-number**: Value to be appended to the system name. Increment this for each system you are using so you don't get confused.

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