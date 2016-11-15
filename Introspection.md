
# TCam Introspection

To allow the usage of our cameras in many languages we use gobject introspection.

To use this interface you have to use our gstreamer modules.
While all modules offer access to their properties through this interface only tcamsrc and tcamsrc allow the iteration of devices.

Tcambin has no own properties but collects the properties of all internally used tcam modules and returns them in a unified list.


    GSList* tcam_prop_get_tcam_property_names (TcamProp* self)

**self**: TcamProp object that shall be queried.
Returns a list of property names that are available.


    gchar *tcam_prop_get_tcam_property_type (TcamProp* self, gchar* name)

**self**: TcamProp object that shall be queried.
Returns a string containing the type the property has. Will be empty if property does not exist.
Possible values are: string, enum, int, boolean, double, button

    gboolean tcam_prop_get_tcam_property (TcamProp* self,
                                          gchar* name,
                                          GValue* value,
                                          GValue* min,
                                          GValue* max,
                                          GValue* def,
                                          GValue* step,
                                          GValue* type,
                                          GValue* flags,
                                          GValue* category,
                                          GValue* group)

**self**: TcamProp object that shall be queried.  
**name**: string containing the name of the property that shall be filled.  
**value**: A GValue containing the value the property currently holds.  
**min**: Minimal value this property allows.  
**max**: Maximum value this property allows.  
**def**: Default value of this property.  
**step**: Stepsize for integer and double values.  
**type**: Possible values are 'integer', 'boolean', 'double', 'button', 'menu' and 'string'  
**flags**: Currently not used  
**category**: Together with group allow you to structure the properties in a more clear way.  
**group**: Together with category allow you to structure the properties in a more clear way.  

Returns TRUE if property infos could successfully be filled.


    GSList* tcam_prop_get_tcam_menu_entries (TcamProp* self, const char* name)

**self**: TcamProp object that shall be queried.  
**name**: Name of the enum property.  
Returns a list of all entries the enum can have. Will be empty on error.

    gboolean tcam_prop_set_tcam_property (TcamProp* self, gchar* name, const GValue* value)

**self**: TcamProp object that shall be queried.  
**name**: string containing the name of the property that shall be set.  
**value**: GValue containing the value that shall be set.  
Returns TRUE if property could be set.  


    GSList* tcam_prop_get_device_serials (TcamProp* self)

**self**: TcamProp object that shall be queried.  
Returns a list of serialnumbers that are available.

    gboolean tcam_prop_get_device_info (TcamProp* self,
                                        const char* serial,
                                        char** name,
                                        char** identifier,
                                        char** connection_type)

**self**: TcamProp object that shall be queried.  
**serial**: serial number of the device that shall be queried.  
**name**: None unique name, typically the camera model (e.g. DFK 23UP031).  
**identifier**: string containing a unique identifier for the backend (e.g. /dev/video0 for v4l2 or "The Imaging Source-12345678" for aravis)  
**connection_type**: backend that is used. currently used options are: unknown, aravis and v4l2  
Returns TRUE if device infos could successfully be filled.
