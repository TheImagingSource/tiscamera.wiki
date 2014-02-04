
## The auto focus module is corrently only supported for Dxx 72UC02 cameras
### Usage

To access the auto focus module of the CMOS cameras, a special firmware needs to be loaded into the camera. The procedure is the same as for switching to UVC mode except that the firmware files that contain an "AF" in the filename need to be choosen instead of the regular ones.

### Example

To update a DMK 72UC02 camera with an auto focus module, update the camera with the following command:

euvccam-fw -u files/dmk72uc02_AF_140.euvc

Afterwards, set the camera to UVC mode:

euvccam-fw -m uvc

The camera needs to be disconnected and reconnected after this procedure. When the update was successful, the focus module will be accessible via the standard V4L2? focus property. 