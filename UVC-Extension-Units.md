**Get access to all properties of the camera**

## How it works

UVC compliant cameras use a provision called "extension unit" to
support custom features that are not already present in the UVC
standard. Among the features supported via the extension unit are the
access of GPIO pins, external trigger and the binning functionality.

To be able to use such features, the uvcvideo driver has to be
configured to use the extension unit of the camera. This is done with
a description of the extension unit's control set in form of a XML
file and a special tool ("uvcdynctrl") that uses this XML description
to configure the driver.


## Getting the uvcdynctrl tool 

On Debian based systems ( like Ubuntu ), there may already is a binary
package *uvcdynctrl* in the package repositories. You can try to install it with

`sudo apt-get install uvcdynctrl`

If it is not already installed or available as package:
The uvcdynctrl tool is part of the libwebcam package. You can download
and build the library as well as the tool from this location:

http://sourceforge.net/projects/libwebcam/



## Using uvcdynctrl

Once uvcdynctrl is installed, you need to call it with the XML
description file of the camera. This needs to be done every time the
camera is connected.

The XML description file can be found in the tiscamera project
repository:

https://github.com/TheImagingSource/tiscamera/tree/master/data/uvc-extensions

To configure the driver, call uvcdynctrl like this:

For usb2 cameras:
`sudo uvcdynctrl  -i tisEUVC.xml -d /dev/video0`

For usb3 cameras:
`sudo uvcdynctrl -i usb3.xml -d /dev/video0`

*Note:* You might need to replace /dev/video0 with the device name of the camera if there is more than one video device present in the system.

### Permanent Solution

If do not want to load the extension units manually you can do the following:

```
sudo mkdir /usr/share/uvcdynctrl/data/199e
sudo cp <tiscamera>/data/uvc-extensions/*.xml /usr/share/uvcdynctrl/data/199e
```

Now everytime you connect a camera the uvc extension units should load automatically.

## Disable debug logging
The uvcdynctrl tends to log a lot of text by default. This should be stopped by change the setting
`debug = 1 `
to
`debug = 0 `
in the file
`/lib/udev/uvcdynctr`
