Cameras like DMK41 already have a uvc mode but do not tell the operating system about this fact.

**The udev rules are only required for USB2.0 CCD cameras.**

## Installing udev rules

To install the udev rules execute the following commands in :

```
cd tiscamera
sudo cp data/udev/80-theimagingsource-cameras.rules /etc/udev/rules.d/
sudo service udev restart
```

Your system should now correctly identify your camera.