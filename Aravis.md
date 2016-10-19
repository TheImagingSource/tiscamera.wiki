The aravis library is used for interacting with The Imaging Source GigE cameras.

For examples on how to use aravis please take a look at `examples/aravis`.

## Where to Download

You can see aravis at:

https://github.com/AravisProject/aravis

Downloading is done with

`git clone https://github.com/AravisProject/aravis.git`

This creates a new directory "aravis" in your current working directory. Change into this directory for the further process.

## Dependencies

You will not only need the concerning libraries, but also the corresponding development header.

The names of the actual packages that can be installed through your package-manager may vary.
Please be aware, that Debian and its derivatives ship header files (that are needed for compilation) in separate packages (usually {package-name}-dev).

An overview can be found in the configure.ac (if you know what to look for)

##### Aravis Requirements
glib-2.0 >= 2.26  
gobject-2.0  
gio-2.0  
libxml-2.0  
thread-2.0  
zlib

##### Aravis Gstreamer Requirements

gstreamer-base-1.0  
gstreamer-app-1.0

##### Aravis Gstreamer-0.10 Requirements

gstreamer-base-0.10  
gstreamer-app-0.10

##### Aravis Viewer Requirements

Additionally to the 'Aravis Gstreamer Requirements' you will need:

gstreamer-video-1.0  
gtk+-3.0  
libnotify  

## Installing the needed packages
Call `sudo apt-get install autoconf intltool  python-gobject-dev gobject-introspection gtk-doc-tools libgstreamer0.10-dev python-gst0.10-dev libxml2-dev`

## How to Build

call `autogen.sh`

call `make` 

call `sudo make install` 

Depending on what you need, you have to call it with different parameter.

The most common are:

#####--enable-viewer
Builds the aravis example application that allows basic interaction with your camera. The viewer needs GTK+3 and libnotify. It is installed with 

`sudo apt-get install libgtk-3-dev libnotify-dev libgstreamer1.0  libgstreamer-plugins-base1.0-dev gstreamer1.0-plugins-bad`

#####--enable-gst-plugin
Build the aravis gstreamer plugin.

#####--enable-gst-plugin-0.10
Build the aravis gstreamer-0.10 plugin.

#####--enable-gtk-doc
Build the aravis documentation.

#####--enable-introspection=yes
Allow interaction with aravis trough gobject introspection. This allows usage of aravis in 
non-c based languages like Python or Perl.

On Ubuntu / Debian it is
`sudo apt-get install libgirepository1.0-dev`

#####--disable-silent-rules
If you want to see the actual compile commands

For an overview over all available arguments try `configure --help`

In case the library is built with
`./autogen.sh --enable-viewer --enable-introspection=yes`
some more packages are needed:
`sudo apt-get install libgirepository1.0-dev libnotify-dev lib-gtk-3-dev`

## General Approach

If a camera capability is not part of arvcamera (e.g. zoom, iris or focus) you can use
arv_camera_get_device to retrieve a device object that allows a more direct interaction.

Since all capabilities the camera has are part of the genicam XML file, you can simply take a look at the description by executing 
`arv-tool-0.4 -n <camera-name> genicam`

The printed information allows you to review how a feature can be addressed.

## Example:

The XML description contains something like:

```Xml
  <Integer Name="Zoom" NameSpace="Custom">
    <Extension>
      <Default>0</Default>
    </Extension>
    <Streamable>Yes</Streamable>
    <pValue>ZoomRegister</pValue>
    <Min>0</Min>
    <Max>100</Max>
  </Integer>
```

What this tells us, is that the feature "Zoom" is defined as an integer with the range 0 to 100.
Since ArvCamera does not offer zoom functionality, we have to get the ArvDevice.
This allows us direct access to all functionality the camera offers.

```C
    ArvCamera* camera;
    ArvDevice* device = arv_camera_get_device(camera); /* device for interaction */
    
    gint64 min;
    gint64 max;
    arv_device_get_integer_feature_bounds(device, "Zoom", &min, &max);          /* Boundaries of Zoom */
    int current_zoom_value = arv_device_get_integer_feature_value(dev, "Zoom"); /* Current value of Zoom */

    /* Set new value */

    int new_zoom_value = 89;
    arv_device_set_integer_feature_value(dev, "Zoom", new_zoom_value); /* Current value of Zoom */
```

This is the same for other features GigE cameras have to offer.

## First time video test
call

`cd gst-0.10`

`./gst-aravis-launch aravissrc ! ffmpegcolorspace ! ximagesink`

If this fails, you may need to set the packet size first. Get the camera name using "arv-tool-0.4". It returns something like:

`The Imaging Source-2051A072`

This is passed for the next property setting:

`arv-tool-0.4 -n "The Imaging Source-2051A072" control GevSCPSPacketSize=1484`

You can also use a bigger packet size:

`arv-tool-0.4 -n "The Imaging Source-2051A072" control GevSCPSPacketSize=2984`

But this works only, if Jumbo Frames are enabled on your network controller.

Bigger packet size works only, if Jumbo Frames are enabled.