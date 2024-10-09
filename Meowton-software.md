# Introduction

For installation instructions, see end of this page.

## Main screen
![](https://github.com/psy0rz/meowton/blob/rpi/3d/software/main.png)

## Statistics per cat

![](https://github.com/psy0rz/meowton/blob/rpi/3d/software/graph.png)

## Feeding schedule

![](https://github.com/psy0rz/meowton/blob/rpi/3d/software/schedule.png)

## Feeder settings 

![](https://github.com/psy0rz/meowton/blob/rpi/3d/software/feeder.png)

## Scale calibration

![](https://github.com/psy0rz/meowton/blob/rpi/3d/software/calibration.png)

# Installation 

NOTE: it probably works on all kinds of Raspberries and operating systems, but I only tested it on a RPI zero W 2 with Ubuntu server v22 64-bit.

* Install your RPI with rpi-imager with `Ubuntu server v22 64-bit`

Dont forget to configure wifi and enable sshd in rpi-imager.

* cleanup useless overhead on the RPI

```console
apt purge snapd multipath-tools
systemctl disable --now unattended-upgrades.service packagekit
```

* Clone this repository and go to the src directory
```console
git clone https://github.com/psy0rz/meowton.git
```

* Install podman and build/start image:

```console
apt install podman-docker -y
cd meowton/src
./podman-build.sh
```

This will take a few minutes.

This also makes sure it automaticly starts on reboot.

* Connect to webinterface at port 80

From there you should be able to calibrate both the cat scale and food scale.






