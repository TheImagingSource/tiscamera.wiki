The aravis library is used for interacting with The Imaging Source GigE cameras.

For examples on how to use aravis please go to `examples/aravis`.

#### Where to find

You can download aravis under the following link:

https://git.gnome.org/browse/aravis/

**Note:** As of commit [81c8bfb4c26f530615f2dd3c61bc140d9c5362bd](https://git.gnome.org/browse/aravis/commit/?id=81c8bfb4c26f530615f2dd3c61bc140d9c5362bd) aravis has switched to gstreamer-1.0.
Please download aravis 0.3.1 if you want to use our gstreamer modules.

#### How to build

call `autogen.sh`

call `configure` 

Depending on what you need you have to call it with different parameter.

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

The printed information allows you to review how a feature can be addressed.

####Example:

The xml description contains something like:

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
Since ArvCamera does not have a Zoom functionality We have to get the ArvDevice.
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
