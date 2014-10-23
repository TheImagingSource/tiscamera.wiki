The Imaging Source cameras are supported on Linux via the [aravis library](Aravis).

## IP Configuration

The Imaging Source cameras ship with DHCP enabled as default. For configuring the GigE cameras network setting use the `camera-ip-conf` tool. It can be found at 
[tools/camera-ip-conf](https://github.com/TheImagingSource/tiscamera/tree/master/tools/camera-ip-conf). There is readme file showing the possible commands. 

In order to list all cameras, enter
`camera-ip-conf-cli -l'

If `camera-ip-conf` cannot find the cameras, please consult the README of `camera-ip-conf` in order to rule out the most common mistakes.


## Troubleshooting
### My camera is not detected.
If your camera is not detected, there are various possible reasons.
*  Assure the camera responds as expected. This can be done via wireshark. If an gvcp pong arrives, the
camera responds correctly.
* Turn of your firewall. It could be filtered
* Turn of rp_filter:

rp_filter is a kernel module that drops packets from addresses that are not within the address range of your network. If your camera happens to use LLA or a static IP not within your network. This may be the reason. o temporarly turn off the rp_filter execute:

`sudo sysctl -w net.ipv4.conf.all.rp_filter=0`

**WARNING**: These actions may pose a security threat to your computer. If there is a professional administrator at your facility, please contact this person to assure your working environment is not endangered by these actions. We do not take responsibility for any damage to you, your system or your environment caused by these actions. **Usage at own risk.**

### I misconfigured my camera.
If the camera has a temporary IP configuration and is not reachable a simple reconnecting of the camera should reset the configuration.

If the static ip is misconfigured and the camera has a address that can not be represented in a reliable way (e.g. broadcast addresses such as 192.168.0.255/24), execute

`camera-ip-conf-cli rescue ip=<IP> subnet=<SUBNET> gateway=<GATEWAY> mac=<MAC>`

To get the mac address of your camera use tools like wireshark to listen to incoming traffic. Your camera should still send pong packets as a response to the discovery pings.

Also have a look at the [Aravis](https://github.com/TheImagingSource/tiscamera/wiki/Aravis) usage in this Wiki.
