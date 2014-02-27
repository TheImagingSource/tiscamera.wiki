Currently, the autofocus module is only supported for Dxx 72UC02 cameras

## Usage

To access the autofocus module of the USB CMOS cameras, a special firmware needs to be loaded onto the camera. The procedure is the same as for switching to UVC mode, except that the firmware files that contain an "AF" in the filename need to be chosen, instead of the regular ones.

## Example

To update a DMK 72AUC02-F camera, update the camera with the following command:

`euvccam-fw -u files/dmk72uc02_AF_140.euvc`

Afterwards, set the camera to UVC mode:

`euvccam-fw -m uvc`

The camera needs to be disconnected and reconnected after this procedure. If the update was successful, the focus module will be accessible via the standard V4L2? focus property. 