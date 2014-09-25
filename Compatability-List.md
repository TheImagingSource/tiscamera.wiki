The following list gives an overview over cameras supported.

###GigE
| Camera | Supported | How |
| --- | --- | --- |
all | YES | [aravis](https://github.com/TheImagingSource/tiscamera/wiki/Aravis)


### USB 3.0
| Camera | Supported | How |
| --- | --- | --- |
all | YES | out of the box


### USB 2.0

Some usb cameras require a firmware update to work under linux.
Simply follow [our guide](https://github.com/TheImagingSource/tiscamera/wiki/Getting-Started-with-USB-Cameras) and use the firmware listed below.

| Camera | Supported | How |
| --- | --- | --- |
DFK ECU010-M12 | YES | out of the box
22 Series | YES | firmware dmk22uc03_163_uvc.euvc
42 Series | YES | firmware dmk42uc03_143.euvc
72 Series | YES | firmware dmk72uc02_162_uvc_euvc
DFK 61BUC03 | NO |
21 Series | YES | [enable udev rules](https://github.com/TheImagingSource/tiscamera/wiki/UDEV-Rules)
31 Series | Partial | [enable udev rules](https://github.com/TheImagingSource/tiscamera/wiki/UDEV-Rules)
41 Series | Partial | [enable udev rules](https://github.com/TheImagingSource/tiscamera/wiki/UDEV-Rules)
51 Series | Partial | [enable udev rules](https://github.com/TheImagingSource/tiscamera/wiki/UDEV-Rules)
61 Series | NO |

### Firewire
| Camera | Supported | How |
| --- | --- | --- |
all | YES | out of the box