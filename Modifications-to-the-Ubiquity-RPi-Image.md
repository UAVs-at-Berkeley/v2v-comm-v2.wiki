This page goes over modifications made to the vanilla [Ubiquity robotics](https://downloads.ubiquityrobotics.com/pi.html) Ubuntu 16.04 based Raspberry Pi (with ROS Kinetic installed) to arrive at our custom image.

This page assumes the Pi is connected to a network with internet access and has the default Ubiquity image downloaded from above installed.

### Disable Unecessary Ubiquity Services
* Run `sudo systemctl disable magni-base.service` to disable Ubiquity's services for their robot since we'll be using our own hardware.
* Run `sudo systemctl disable roscore.service` to avoid `roscore` starting at startup on its own.

### Install rosflight
install rosflight with `sudo apt install ros-kinetic-rosflight-pkgs` and run `sudo apt update` and `sudo apt upgrade`.

### Enable the Camera Module for RPi Cam
1. Run the `rapsi-config` tool to enable the camera module
`sudo raspi-config > interfacing options > Camera`

2. Now reboot `sudo reboot now`
3. To test that the camera is supported and detected run

`vcgencmd get_camera`

this should report: `supported=1 detected=1`

A test picture can be taken with

`raspistill -o output.jpg`

this should display a short preview then take an image named `output.jpg` to the home directory.

### Setup the Vehicle Environment
After an install of the image some modifications of the environment need to happen (we need unique hostnames for each quadcopter for example). These are outlined in the [Install Custom RPi Image Instructions](https://github.com/UAVs-at-Berkeley/v2v-comm-v2/wiki/Install-the-Custom-Raspberry-Pi-Image).

### Copying a Modified Raspberry Pi Image

Reference material on this topic can be found [here](https://raspberrypi.stackexchange.com/questions/311/how-do-i-backup-my-raspberry-pi).

After a vanilla Raspberry Pi distribution (the Ubiquity distribution with ROS Kinetic, in our case) has been installed and modified with the appropriate packages, the image can be resaved for installation on other Raspberry Pis. In Ubuntu:

1. Install GParted - a GUI partition manager for Ubuntu

   `sudo apt install gparted`

2. Shutdown the Pi and plug in its SD card into the Ubuntu machine

3. Launch GParted, find the 2 partitions of the Pi image (PI_BOOT and PI_ROOT). Whichever is listed second in the partition list will have the greatest number of "sectors". Right click on the partition and hit `information`, and copy the "last sector" number which determines the total number of bytes to copy into the resultant .img file.

4. Run `dd` to copy the files (for the SD card mounted at `/dev/sdc` and a last sector of `31116287`):

   `sudo dd if=/dev/sdc of=pi.img bs=512 count=31116287`

**Note:** Using `dd` as described copies all the contents of the SD card (including free space), so the image file created will be as many gigabytes as the SD card has storage for. This should be avoidable (TODO).
