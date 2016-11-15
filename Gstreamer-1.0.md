We offer a range of gstreamer modules to ease the usage of The Imaging Source cameras.

Currently only gstreamer 1.0 is supported.

For useful environment variables take a look at [the gstreamer documentation](http://gstreamer.freedesktop.org/data/doc/gstreamer/head/gstreamer/html/gst-running.html).
It describes how to use plugins without installation and how to retrieve more information for debugging purposes.

##Modules

### tcamsrc

Our general purpose gstreamer source for all cameras. You can use this to address USB and GigE cameras.
Retrieve video streams and adjust properties through [[gobject introspection|Introspection]].

To address a specific camera simply refer to it through its serial number

`gst-launch-1.0 tcamsrc serial=12345678 ! videoconvert ! xvimagesink`

### tcamautoexposure

To allow automatic exposure and gain correction, simply but this somewhere in your gstreamer pipeline

`gst-launch-1.0 tcamsrc ! tcamautoexposure ! videoconvert ! xvimagesink`

### tcamwhitebalance

Since color cameras only offer bayer images this module tries to automatically correct these issues to allow a correct color display.

`gst-launch-1.0 tcamsrc ! video/x-bayer ! tcamwhitebalance ! bayer2rgb ! videoconvert ! xvimagesink`

### tcamautofocus

Allows automatic adjustment of focus values for zoom cameras. You will need a program around the gstreamer pipeline to properly activate a focus adjustment

### tcambin

Our convenience wrapper around our other modules. Instead of manually adding them to your pipeline you can add tcambin, which will automatically use src, autoexposure, whitebalance and focus internally when possible.

`gst-launch tcambin ! videoconvert ! autovideosink`

## External Modules

If you are new to gstreamer there are several modules you should be aware of in order to retrieve images.
### v4l2src

Gstreamer module to retrieve image buffers from v4l2 devices. All USB cameras can be interacted with through this module.
### aravissrc

To allow interaction with GigE network cameras the aravis library offers a module for video streaming.

### bayer2rgb

For conversion of bayer images to rgb we advise you use this module.

### capssetter

Capssetter allows you to overwrite existing caps or to add information to existing ones.

### tee

Tee allows you to send a buffer to multiple modules at once.
A typical example would be to send a videostream to a window for live preview
and to additionally process it in the background.

After adding tee always use a queue to ensure that the following pipeline runs
in its own thread.

For further info please consult the
[gstreamer info](https://gstreamer.freedesktop.org/data/doc/gstreamer/head/manual/html/section-threads-uses.html).

### How GStreamer searches for modules
GStreamer uses the `GST_PLUGIN_SYSTEM_PATH_1_0` environment variable to search for modules. It is recommended to set this variable according to your system. An example is

`GST_PLUGIN_SYSTEM_PATH_1_0=:/home/<user>/tis/tiscamera/build/src/gstreamer-1.0:/home/<user>/.$:/home/<user>/tis`

### Sample pipeline for DFK 41AUC02
This sample pipeline employs the debayering, auto white balance and auto exposure modules:

`gst-launch-1.0 tcamsrc ! video/x-raw,format=GRAY8,width=1280,height=960,framerate=30/1 ! tcamautoexposure
 ! tcamwhitebalance ! bayer2rgb ! videoconvert ! ximagesink`

If you always want to use autoexposure and/or debayer you can also use `tcambin`
`gst-launch-1.0 tcambin ! video/x-raw,format=RGBx,width=1280,height=960,framerate=30/1 ! ximagesink`

Please refer also to [First Steps](https://github.com/TheImagingSource/tiscamera/wiki/First-Steps)
