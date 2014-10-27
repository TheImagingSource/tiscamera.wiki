# Getting Started with your USB 2.0 on a Rasperry PI

You need to install gcc 4.8. Therefore, you may need to update your current version from wheezy to to jessie.

Change all occurrences of "wheezy" to "jessie" in `/etc/apt/source.list`. Enter
`sudo apt-get update`

`sudo apt-get upgrade`

`sudo rpi-update`


Then reboot.

Follow the advises for the firmware update at https://github.com/TheImagingSource/tiscamera/wiki/Getting-Started-with-USB-Cameras

When you finished this taskm you have installed guvcview. Try it and do not be alerted, if you see gray scale only. This is intended, because our cameras do provide bayer raw data only. In the next step, build the gstreamer pipeline modules.

Make sure, you use gcc version 4.8. Call

`gcc -version `

for checking.

Then some packages need to be installed:

`sudo apt-get install autoconf`

`sudo apt-get install libglib2.0`

`sudo apt-get install libudev-dev`

`sudo apt-get install libgstreamer0.10`

`sudo apt-get install gstreamer0.10-plugins-base`


After these packages have been installed, change into the "src" directory of the directory, where you downloaded from the github.

Once in there, call

`./bootstraph.sh`

`./configure`

If configure does not show errors, call `make`.

You will find some information at https://github.com/TheImagingSource/tiscamera/tree/master/src. See the Readme.

For Gstreamer will find the new build pipeline modules, you should add a new environment variable, that
contains the path to them:

`GST_PLUGIN_PATH=:/home/pi/tiscamera/src`

For doing this permanently in in the bash, change your ~/.bashrc:

Add the  line at the bottom of the file:  

`     export GST_PLUGIN_PATH=:/home/pi/tiscamera/src`

and save.

Now you can try some pipelines as shown at https://github.com/TheImagingSource/tiscamera/wiki/First-Steps at the bottom. 

The images should be colorized and the exposure time should be set autamtically according the current light 
situation. Please keep in mind, the Rasperry PI being a little bit too weak for full resolution and frame rate
of your camera.

