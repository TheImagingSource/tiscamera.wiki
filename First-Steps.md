This guide aims to help you with your first steps towards using your "The Imaging Source" camera.
We will show you how to retrieve your first image and how you can configure your camera.


## Getting the camera running

For most of our cameras you are already done!

| GigE     | USB      | Firewire |
|----------|----------|----------|
| Connect your camera, it will automatically try and get an IP address via DHCP. | Usb2 cameras require additional steps. You can follow the instructions [here](Getting Started with USB cameras).   Usb3 works out of the box. | Connect your camera and you are done. |

Now lets check if the camera is up and running:

| Step | GigE | USB | Firewire | 
|---|---|---|---|
| List cameras | arv-tool-0.4 | ls /dev/video* | ls /dev/fw* |
| Get a live stream | arvviewer | guvcview(1) | coriander(1) |

(1): These are applications you can install through your package manager.

When attaching your camera you should be able to see a new device.
By opening the camera with the live application you should see a live stream and be able to adjust some basic settings.


We offer additional libraries for tasks such as whitebalance or auto exposure. For these you will have to compile our [gstreamer modules](Linux Support via Gstreamer Modules).

## Where to continue

If you wish to directly interact with your camera you should take a look at the corresponding APIs.

| GigE | USB | Firewire |
|---|---|---|
| aravis | [v4l2](http://linuxtv.org/downloads/v4l-dvb-apis/) | [libdc1394](http://damien.douxchamps.net/ieee1394/libdc1394/) |

## Building Gstreamer modules
If you use guvview, you will receive a gray scale like image, even if you have a color camera. You may see a checkerboard pattern, which is the result of the Bayer Mosaic pattern on the sensor. For getting color cameras and also for having white balance and auto exposure, you must build some gestreamer modules. You find them at [TIS GStreamer modules](https://github.com/TheImagingSource/tiscamera/tree/master/src). There is a `readme` showing, how to build them.
(You may need to install autoconf `sudo apt-get install autoconf` for the `bootstrap.sh`.)

Also you need gcc minimum version 4.8.

GStreamer uses the `GST_PLUGIN_PATH` environment variable for search paths to modules. It is recommended to set this variable according to your system. An example is

`GST_PLUGIN_PATH=:/home/<user>/tis/tiscamera/src:/home/<user>/.$:/home/<user>/tis`

After the modules have been built and the environment variable has been set, GStreamer can be used:

For example DFK 42AUC02, 1280x960 with 30 frames per second:
`gst-launch-0.10 v4l2src ! video/x-raw-gray,width=1280,height=960,framerate=30/1 ! tis_auto_exposure ! tiscolorize ! tiswhitebalance ! bayer2rgb ! ffmpegcolorspace ! videoscale ! ximagesink `

Sample for DFK 72AUC02, 2592x1944 with ~6 frames per second:
`gst-launch-0.10 v4l2src ! video/x-raw-gray,width=2592,height=1944,framerate=5.98/1 ! tis_auto_exposure ! tiscolorize ! tiswhitebalance ! bayer2rgb ! ffmpegcolorspace ! videoscale ! ximagesink `




