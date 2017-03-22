# Basic Vision
Basic vision on a Raspberry Pi uses the OpenCV libraries to create an MJPEG server and pipe camera feed into it. You can then type in the IP of the Pi and then the port number of the server and see the camera server and/or camera feed.

## Static IP
However, based on how the Pi would get it’s IP address when attached to the FRC radio, it could start up the program and create static IP MJPEG servers before the DHCP on the radio can assign the Pi an IP address. This leads to a host of problems, specifically that you can’t see the MJPEG streams. However, you can set a static IP address that the servers will automatically take, even if the radio has not started up yet. This will allow you to get the camera streams when the radio starts up, in most cases, no matter what.
1.	Start up a terminal on the Raspberry Pi.
2.	Type “ifconfig” and find your ethernet network interface (it should be eth0).
3.	Type in “sudo nano /etc/dhcpcd.conf”. This will open the dhcpcd.conf file in a command line text editor.
4.	Add the following lines to the file:
interface eth0
static ip_address = 10.TE.AM.7 (7 can be replaced with any number as long as there are no conflicts with other IPs)
static routers = 10.TE.AM.1 (This is the IP of your radio)
static domain_name_servers = 255.255.255.0
5.	Save the file and reboot your Pi. Congratulations! You Pi should now have a static IP that communicates with the radio. Make sure to disable your wireless by typing in “sudo ifconfig wlan0 down”
If you aren’t using a Raspberry Pi, it shouldn’t be too difficult to find a tutorial on the internet for your machine/OS.

## Code Outline
