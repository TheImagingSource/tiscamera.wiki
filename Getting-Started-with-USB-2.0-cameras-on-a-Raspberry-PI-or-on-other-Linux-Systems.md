# Getting Started with USB cameras on a Raspberry PI or on other Linux Systems
** This is for GStreamer 0.10 and the tiscamera gstreamer-0.10 branch! **

In case you use an USB 2.0 CMOS camera, e.g. DFK 72BUC02, DFK 22BUC03, DFK 42BUC02 and so on, please follow the advises for the firmware update at https://github.com/TheImagingSource/tiscamera/wiki/Getting-Started-with-USB-2.0-CMOS-Cameras.
If you use an USB 3.0 camera, e.g. DFK 23U*, **no firmware update is necessary**.

When you finished this task you have installed guvcview. Try it and do not be alerted, if you see gray scale image only. This is intended, because our cameras provide bayer raw data only. (On ARM CPUs guvcview may does not work caused by a known error querying the CPU clock or similar.)
In the next step, build the Gstreamer pipeline modules. Clone the The Imaging Source repository in order to get tools and GStreamer module source codes:

`git clone https://github.com/theimagingsource/tiscamera -b gstreamer-0.10 tiscamera-0.10`

In your home directory or your current directory a new directory "tiscamera-0.10" was created.

Then some more packages need to be installed, so please enter:

`sudo apt-get install autoconf libglib2.0 libudev-dev libgstreamer0.10 gstreamer0.10-plugins-base gstreamer0.10-plugins-good gstreamer0.10-plugins-bad gstreamer0.10-tools gstreamer-plugins-base0.10-dev`


After these packages have been installed, change into the "tiscamera/src" directory of the directory, where you downloaded from the github.

Once in there, enter

`./bootstrap.sh`

`./configure`

If Aravis support for GigE cameras is wanted, call

`./configure  --enable-aravis`

If configure does not show errors, enter 

`make`

You will find some information at https://github.com/TheImagingSource/tiscamera/tree/master/src. See the Readme.

To make Gstreamer find the new built pipeline modules, enter

`make install`

Now you can try some pipelines as shown at https://github.com/TheImagingSource/tiscamera/wiki/First-Steps at the bottom. 
A sample pipeline for the DFK 72AUC02 using 640x480 at 15 fps is on a Rasbperry PI is:

`gst-launch-0.10 v4l2src ! video/x-raw-gray,width=640,height=480,framerate=15/1 ! tisvideobufferfilter ! tis_auto_exposure ! tiscolorize ! queue ! tiswhitebalance ! queue ! bayer2rgb ! queue ! ffmpegcolorspace ! ximagesink` 

The images should be colorized and the exposure time should be set automatically according the current light 
situation. Please keep in mind, the Raspberry PI being a little bit too weak for full resolution and frame rate
of your camera. The "queue" modules are used to distribute the white balancing and debayering on differnt cores or your CPU. Of course, makes sense only, of your CPU has more than one core, like the Raspberry PI 2.

If you have a faster computer than a PI or a different color camera, you can try:

`gst-launch-0.10 v4l2src ! video/x-raw-gray ! tisvideobufferfilter ! tis_auto_exposure ! tiscolorize ! queue ! tiswhitebalance ! queue ! bayer2rgb ! queue ! ffmpegcolorspace ! ximagesink` 

If you have a monochrome camera, starting with "DMK" or "DMM" in its model name, you may try

`gst-launch-0.10 v4l2src ! video/x-raw-gray ! tisvideobufferfilter ! tis_auto_exposure ! ffmpegcolorspace ! ximagesink` 

In case, you have more than one camera connected to your computer, e.g. you use a laptop with an built in web cam, you may need to identify the camera. Enter

`ls /dev/vid*`

It returns e.g.

/dev/video0 /dev/video1

So if /dev/video1 is your The Imaging Source camera, you can enter a pipeline as

`gst-launch-0.10 v4l2src device=/dev/video1 ! video/x-raw-gray ! tisvideobufferfilter ! tis_auto_exposure ! tiscolorize ! queue ! tiswhitebalance ! queue ! bayer2rgb ! queue ! ffmpegcolorspace ! ximagesink` 










