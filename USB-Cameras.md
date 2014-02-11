Our USB cameras are UVC compatible. You can interact with them via the v4l2 driver. It should already be part of your distribution/kernel.

Be aware that due to an error in the uvc driver bayer 8-bit patterns are not correctly interpreted.
However, we will guide you around this problem.
## USB3

Your camera should work out of the box.
## USB2

To enable USB2 cameras under linux you need to upload a modified firmware to your camera. You can find the guide to do this [here](Getting Started with USB cameras).

This sections assumes you only have one camera connected. If you have more than one camera (e.g. because you are working on a laptop with integrated webcam) you may have to change the number of your video device.

1. Connect your camera.

2. run ` ls /dev/video0 `
  If the device exists your camera is identified correctly.

3. Start a video application of your choice.

A general application that is very standard compliant is `guvcview`. You can install it through your package manager. 

Another method to quickly display an image is:
     
`mplayer tv:// -tv driver=v4l2:device=/dev/video0`