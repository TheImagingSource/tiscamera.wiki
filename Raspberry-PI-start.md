# Getting Started with USB 2.0 cameras on a Raspberry PI

Follow the advises for the firmware update at https://github.com/TheImagingSource/tiscamera/wiki/Getting-Started-with-USB-Cameras

When you finished this task you have installed guvcview. Try it and do not be alerted, if you see gray scale only. This is intended, because our cameras do provide bayer raw data only. In the next step, build the gstreamer pipeline modules. You need to install gcc 4.8 for compiling them:

`sudo apt-get install gcc-4.8 g++-4.8`

`sudo update-alternatives --remove-all gcc`

`sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-4.6 10`

`update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-4.8 30`

`sudo update-alternatives --remove-all g++`

`sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-4.6 10`

`sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-4.8 30`


Make sure, you use gcc version 4.8. Call

`gcc --version `

for checking.

Now clone the The Imaging Source repository in order to get tools and GStreamer module source codes:

`git clone https://github.com/theimagingsource/tiscamera`

In your home directory a new directory "tiscamera" was created.

Then some more packages need to be installed:

`sudo apt-get install autoconf libglib2.0 libudev-dev libgstreamer0.10 gstreamer0.10-plugins-base gstreamer0.10-plugins-good gstreamer0.10-plugins-bad gstreamer0.10-tools gstreamer-plugins-base0.10-dev`

After these packages have been installed, change into the "src" directory of the directory, where you downloaded from the github.

Once in there, call

`./bootstrap.sh`

`./configure`

If configure does not show errors, call `make`.

You will find some information at https://github.com/TheImagingSource/tiscamera/tree/master/src. See the Readme.

For Gstreamer will find the new build pipeline modules, you should add a new environment variable, that
contains the path to them:

`GST_PLUGIN_PATH=:/home/pi/tiscamera/src`

For doing this permanently in in the bash, change your ~/.bashrc:

Add the  line at the bottom of the file:  

`export GST_PLUGIN_PATH="$GST_PLUGIN_PATH:/home/pi/tiscamera/src:$HOME/.gst_plugins:$E_GST_0_10"`

and save.

Now you can try some pipelines as shown at https://github.com/TheImagingSource/tiscamera/wiki/First-Steps at the bottom. 
A sample pipeline for the DFK 72AUC02 using 640x480 at 15 fps is:

`gst-launch-0.10 v4l2src ! video/x-raw-gray,width=640,height=480,framerate=15/1 !videorate ! video/x-raw-gray,framerate=3/2 ! tis_auto_exposure ! tiscolorize ! tiswhitebalance ! bayer2rgb ! ffmpegcolorspace ! ximagesink` 

The images should be colorized and the exposure time should be set autamtically according the current light 
situation. Please keep in mind, the Rasperry PI being a little bit too weak for full resolution and frame rate
of your camera. The videorate module is used to slow down the frame rate to 3 fps, so the Rasberry's CPU load is not too high.