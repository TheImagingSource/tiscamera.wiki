The aravis library is used for interacting with GigE cameras.

For examples on how to use aravis please go to `examples/aravis`.

#### Where to find

You can download aravis under the following link:

https://git.gnome.org/browse/aravis/

#### How to build

call `autogen.sh`

call `configure` depending on what you need you have to call it with different parameter.

The most common are:

#####--enable-viewer
Builds the aravis example application that allows basic interaction with your camera.

#####--enable-gst-plugin
Build the aravis gstreamer plugin.

#####--enable-gtk-doc
Build the aravis documentation.

#####--enable-introspection=yes
Allow interaction with aravis trough gobject introspection. This allows usage of aravis in 
non-c based languages like Python or Perl.

#####--disable-silent-rules
If you want to see the actual compile commands


#### General approach

If a camera capability is not part of arvcamera (e.g. zoom, iris or focus) you can use
arv_camera_get_device to retrieve a device object that allows a more direct interaction.

Since all capabilities the camera has are part of the genicam xml you can simply take a look at the description by executing 
`arv-tool-0.4 -n <camera-name> genicam`

The printed information allow you to review how which feature can be addressed.

arv_device_set_integer_feature_value(dev, "Zoom", 0);
