The Imaging Source cameras are supported on Linux via the [aravis library](Aravis).

## IP Configuration

The Imaging Source cameras ship with DHCP enabled as default. For configuring the GigE cameras network setting use the `camera-ip-conf` tool. It can be found at 
[tools/camera-ip-conf](https://github.com/TheImagingSource/tiscamera/tree/master/tools/camera-ip-conf). There is readme file showing the possible commands. 

In order to list all cameras, enter
`camera-ip-conf-cli -l'

If `camera-ip-conf` cannot find the cameras, please consult the README of `camera-ip-conf` in order to rule out the most common mistakes.

