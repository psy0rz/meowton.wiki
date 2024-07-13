# Software

* Install your RPI with rpi-imager with Ubuntu server 22 64-bit

* cleanup useless overhead on the RPI

```console
apt purge snapd multipath-tools
systemctl disable --now unattended-upgrades.service packagekit
```


* install podman and build/start image

```console
apt install podman-docker -y
./podman-build.sh
```



