**If you have a CCD camera you do not need a firmware update but simply need to tell the driver
that it should handle the camera. If you want to know how to do that [go here](https://github.com/TheImagingSource/tiscamera/wiki/UDEV-Rules).**

**The mentioned euvccam-fw tool is for USB 2.0 CMOS camera only. They are:**
* DFK 22BUC03
* DMK 22BUC03
* DFK 22AUC03
* DMK 22AUC03
* DFK 22AUC03-F
* DMK 22AUC03-F
* DFK 42AUC02
* DFK 42BUC02
* DFK 72BUC02
* DMK 72BUC02
* DFK 72AUC02
* DMK 72AUC02
* DFK 72AUC02-F
* DMK 72AUC02-F

If you have another camera model, the euvvcam-fw program will **not** handle them.

You will need a machine with a recent Linux distribution to follow the steps in this document.

The distribution used to generate these instructions was Ubuntu 12.04 (precise).

First of all, ensure that your machine has the required dependencies:

`sudo apt-get install git build-essential pkg-config libglib2.0-dev libusb-dev guvcview`

You are now ready to follow the steps in this document.

It is advised to only have one camera connected at a time to prevent confusion.

**Important: Please only follow these steps if you want to use the camera under Linux.
If you want to use your camera under Windows we advice to return to your original firmware.**


## Getting and Building the Firmware Tool
Lets start with getting the current version of the tools and software. CD into a working directory and run the following command:

`git clone https://github.com/TheImagingSource/tiscamera.git`
 
You should get some output similar to this:

> Cloning into 'tiscamera'...  
> remote: Counting objects: 14, done.  
> remote: Finding sources: 100% (14/14), done.  
> remote: Total 14 (delta 1)  
> Unpacking objects: 100% (14/14), done.  

Now we can build the firmware tool:

`cd tiscamera/tools/euvccam-fw/`  
`make`  

> gcc -O0 -g -o euvccam-fw euvccam-fw.c `pkg-config --cflags --libs libusb glib-2.0`


Check if the tool is working and detects your camera correctly:

`sudo ./euvccam-fw -p`  
> Manufacturer String: The Imaging Source  
> Product String: DFK 72UC02  
> Serial Number String: 12345678  
> PID: 8207  
> Flags: 0  
 

## Switch Camera Interface Mode and Color Format

To be able to use the camera with standard software, you need to switch the interface mode to UVC mode and the color format to monochrome.

**IMPORTANT:**
Even if you have a color camera, you still have to use the monochrome firmware.
This is because the UVC driver does not correctly propagate the image formats.
The image your color camera outputs will still be in color, you only have to declare it as such.

Select the correct firmware version according to your camera model. The firmware tool will reject a firmware file that does not match your camera.

For the Dxx 72UC cameras, use the following command:

`sudo ./euvccam-fw -u ../../data/firmware/usb2/dmk72uc02_129.euvc `

For the Dxx 22UC cameras, use the following command:

`sudo ./euvccam-fw -u ../../data/firmware/usb2/dmk22uc03_135.euvc `
 

You should get an output similar to this:

> firmware basename: 'files/dfk72uc02_[0-9]*.euvc'  
> ->using file: 'dmk72uc02_129.euvc'  
> ->backup file: 'backups/backup_0.euvc'  
> Upload firmware version: 129  
> Creating backup file...  
> Current config: Vendor = 'The Imaging Source', Product = 'DFK 72UC02', Serial = '12345678'  
> Uploading image file...  
> 0k written  
> 1k written  
> 2k written  
> 3k written  
> 4k written  
> 5k written  
> 6k written  
> 7k written  
> 8k written  
> 9k written  
> 10k written  
> 11k written  
> 12k written  
> 13k written  
> 14k written  
> 15k written  
> Updating strings...  
> !!! IMPORTANT !!!  
> Please save this application and the backup files for future reference!  
> A backup of the old firmware was created here: backups/backup_0.euvc  
> To return to the original firmware, use the following command:  
> ./euvccam-fw -u backups/backup_0.euvc
 

**After that, disconnect and reconnect the camera!**

Now we need to put the camera into UVC mode. This is done with the following command:

 tiscamera/tools/euvccam-fw$ `sudo ./euvccam-fw -m uvc`
 Switching camera to UVC mode
 

After that, disconnect and reconnect the camera, once again!

Lets check whether it worked:

`sudo ./euvccam-fw -p`
> Manufacturer String: The Imaging Source  
> Product String: DFK 72UC02  
> Serial Number String: 12345678  
> PID: 8307  
> Flags: 1  

The PID is 0x8307 now and Flags are set to 1 which indicates that the UVC mode is in effect.

### Returning to Factory Defaults

To undo the modifications above, you can upload a backup of the EEprom image that was created during the firmware update.

This is done by running the following command:

 `tiscamera/tools/euvccam-fw$ sudo ./euvccam-fw -u backups/backup_0.euvc `
 

Note: You may need to change the backup number, if you uploaded more than one backup!