This guide aims to help you with your first steps towards using your "The Imaging Source" camera.
We will show you how to retrieve your first image and how you can configure your camera.


## Getting the camera running

For most of our cameras you are already done!

| GigE     | USB      | Firewire |
|----------|----------|----------|
| Connect your camera, it will automatically try and get an IP address via DHCP. | Usb2 cameras require additional steps. You can follow the instructions [here](Getting Started with USB cameras).   Usb3 works out of the box. | Connect your camera and you are done. |

Now lets check if the camera is up and running:

| Step | GigE | USB | Firewire | 
|---|---|---|---|
| List cameras | arv-tool-0.4 | ls /dev/video* | ls /dev/fw* |
| Get a live stream | arvviewer | guvcview(1) | coriander(1) |

(1): These are applications you can install through your package manager.

When attaching your camera you should be able to see a new device.
By opening the camera with the live application you should see a live stream and be able to adjust some basic settings.


We offer additional libraries for tasks such as whitebalance or auto exposure. For these you will have to compile our [gstreamer modules](Linux Support via Gstreamer Modules).

## Where to continue

If you wish to directly interact with your camera you should take a look at the corresponding APIs.

| GigE | USB | Firewire |
|---|---|---|
| aravis | [v4l2](http://linuxtv.org/downloads/v4l-dvb-apis/) | [libdc1394](http://damien.douxchamps.net/ieee1394/libdc1394/) |