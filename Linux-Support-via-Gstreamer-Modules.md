We offer a range of gstreamer modules to ease the usage of The Imaging Source cameras.

Currently only gstreamer 0.10 is supported.

For useful environment variables take a look at [the gstreamer documentation](http://gstreamer.freedesktop.org/data/doc/gstreamer/head/gstreamer/html/gst-running.html).
It describes how to use plugins without installation and how to retrieve more information for debugging purposes.

##Modules
### tiscolorize
USB color cameras cannot be used in a straight forward manner due to issues in the UVC driver. This modules implements an automatic re-colorization of the retrieved image buffers.

### tis_auto_exposure

To allow automatic exposure and gain correction, simply but this somewhere in your gstreamer pipeline

`gst-launch v4l2src ! tis_auto_exposure auto-exposure=true ! ffmpegcolorspace ! xvimagesink`

In case you use a color camera, such as DFK 22, DFK 42 or DFK 72, you should insert the tiscolorize module before the tis_auto_expsoure:

`gst-launch v4l2src ! tiscolorize ! tis_auto_exposure auto-exposure=true ! ffmpegcolorspace ! xvimagesink`

### tiswhitebalance

Since color cameras only offer bayer images this module tries to automatically correct these issues to allow a correct color display.

`gst-launch v4l2src ! tiscolorize ! tiswhitebalance ! bayer2rgb ! ffmpegcolorspace ! xvimagesink`

## External Modules

If you are new to gstreamer there are several modules you should be aware of in order to retrieve images.
### v4l2src

Gstreamer module to retrieve image buffers from v4l2 devices. All USB cameras can be interacted with through this module.
### aravissrc

To allow interaction with GigE network cameras the aravis library offers a module for video streaming.

### bayer2rgb

For conversion of bayer images to rgb we advise you use this module. 

### How GStreamer searches for modules
GStreamer uses the `GST_PLUGIN_PATH` environment variable for search paths to modules. It is recommended to set this variable according to your system. An example is

`GST_PLUGIN_PATH=:/home/<user>/tis/tiscamera/src:/home/<user>/.$:/home/<user>/tis`

### Sample pipeline for DFK 41AUC02
This sample pipeline employs the debayering, auto white balance and auto exposure modules:

`gst-launch-0.10 v4l2src ! video/x-raw-gray,width=1280,height=960,framerate=30/1 ! tis_auto_exposure
! tiscolorize ! tiswhitebalance ! bayer2rgb ! ffmpegcolorspace ! videoscale ! ximagesink
`

Please refer also to [First Steps](https://github.com/TheImagingSource/tiscamera/wiki/First-Steps)