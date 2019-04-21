The v2v project maintains its own Raspberry Pi image which is ready to use with all the tools and modifications necessary to run our code. It is based off of a Ubiquity Robotics distribution of Ubuntu 16.04 which has ROS Kinetic pre-installed (those downloads are available [here](https://downloads.ubiquityrobotics.com/pi.html)). Our image has the following modifications:
* rosflight modules installed
* OpenCV + contrib modules installed
* Pi cam drivers enabled
* Ubiquity robot specific drivers disabled
* roscore does not startup by default as with Ubiquity's distribution

### Install Instructions

1. Download the zipped image file from our Google Drive [here](https://drive.google.com/drive/folders/1qQQZe3uNSqswM2j4nVVezfpld9HiHE4D?usp=sharing), it is not necessary to unzip it.
2. Download Etcher, a GUI image flashing tool, available [here](https://www.balena.io/etcher/).
3. Plug the SD card into your computer and flash the device using Etcher, be sure to select the correct storage device and zipped image file.

### System Configuration

1. The pi should boot up in access point mode with a network called `black_piXXXX` with `XXXX` part of the MAC address of the device. Connect to the access point's wireless network:

```
SSID: black_piXXXX
Pass: robotseverywhere
```

2. ssh into the pi with `ssh ubuntu@10.42.0.1`, the password is `ubuntu`.

Note: in the case that ssh-ing into the pi gives you trouble on the first try, add the key to your known hosts:

`ssh-keygen -R 10.42.0.1`

3. Now we'll change the hostname of this pi to reflect the vehicle this device belongs to. We'll use Ubiquity's `pifi` networking utility to set the hostname. `sudo pifi set-hostname "white_pi"` for the white v2v vehicle for example.
4. Then disable the access point and connect the pi to a network for usage with ROS. Run `sudo pifi add "SSID" "PASSWORD"`. In the UAV lab the v2v project uses its own network/router:

```
sudo pifi add "8 Via Robotics" "rosrouter"
```

4. Then reboot with `sudo reboot now` in order for changes to take place. Disconnect from the pi's wifi access point and reconnect to the proper network (8 Via Robotics in the case of the v2v project).
5. Find the pi's new IP address on this network (by accessing the router's administration page for example) and ssh back into it to test ros is working.
6. To test that ros is working properly try running `roscore`. If it comes up with network related errors try reseting the following environment variables:

### ROS Network Setup

```
export ROS_HOSTNAME=localhost
export ROS_MASTER_URI=http://localhost:11311
```

Now try again: `roscore`

If `roscore` runs without issue you're ready to start testing some v2v code!

### Reference Materials
Ubiquity [`pifi` networking tool](https://learn.ubiquityrobotics.com/connect_network)