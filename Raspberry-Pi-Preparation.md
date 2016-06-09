This page explains the preparations done on the Raspberry Pi, in order to setup the environment.

# Quick start
In case you want to reproduce this project, we [provide the image of our Pi](http://raw.steilerDev.de/glasbran/Hackathon---Homeautomation/hackathon_pi.img.gz), which you can download and [install](https://www.raspberrypi.org/documentation/installation/installing-images/) to your Raspberry Pi 1 Model B with a compatible USB Wifi Dongle (we used the [Bolse 300mbps Wifi Wireless-N USB adapter](http://www.mybolse.com/product/detail_B00HZYXHJU.html), we haven't tested other dongles, however make sure your dongle is compatible with Linux).

# OS Installation
The operating system Raspbian was chosen to be used in this project. The system was installed on on a fresh FAT32 formatted Samsung SDHC card with a capacity of 8GB. The latest build (as of 5th of June 2016) from [raspberrypi.org](https://www.raspberrypi.org/downloads/raspbian/) was used. The "command line" installation process described [here](https://www.raspberrypi.org/documentation/installation/installing-images/mac.md) was used in order to finalise the initial setup.

## Basic OS configuration
Initially an `apt-get update & apt-get upgrade` was performed, followed by installing the following essential packages:
* tmux
* vim
* wget
* git

Afterwards the ssh daemon was configured to allow public/private key authentication and the password of the `pi`-user was changed to `Password1!`. Since this is a demo environment, this weak and publicly available password is good enough. For production use, this should be changed to a public/private key only authentication.

## Fixing locale warning
During the installation using `apt-get`, the warning "perl: warning: Setting locale failed." appeared. In order to fix this problem missing locales can be generated using `locale-gen en_US.UTF-8` and set using:
```
export LANGUAGE=en_US.UTF-8
export LANG=en_US.UTF-8
export LC_ALL=en_US.UTF-8
locale-gen en_US.UTF-8
dpkg-reconfigure locales
```

## Connecting to the Raspberry Pi
In order to connect to the Raspberry Pi using `ssh` you have to connect to the Wifi of the Pi first using the following credentials:

| SSID | Password |
| ------------- |-------------:|
| Homeautomation_Hackathon | Password1! |

Afterwards, you can ssh to the Pi using the following command: `ssh pi@192.168.10.1`. When aked to provide a password, enter `Password1!`.

# Raspberry Pi Wifi router setup
In order to use the Raspberry Pi as a central management point and circumventing potential problems with the available Wifi at the Hackathon, the Raspberry Pi will use a [Bolse 300mbps Wifi Wireless-N USB adapter](http://www.mybolse.com/product/detail_B00HZYXHJU.html) to act as an independent wifi router.

The tutorial available at [Raspberry HQ](http://raspberrypihq.com/how-to-turn-a-raspberry-pi-into-a-wifi-router/) was used to setup the access point and DHCP service. 

Fortunately the USB Wifi dongle was successfully detected, without the need of installing a third party driver. 

## Access point configuration configuration (hostapd)
In order to use the Raspberry Pi as access point, `hostapd` needs to be installed, as described in [the tutorial](http://raspberrypihq.com/how-to-turn-a-raspberry-pi-into-a-wifi-router/). In opposite to the tutorial we used the current version 2.0 of `hostapd` available from [jenssegers' Github repository](https://github.com/jenssegers/RTL8188-hostapd).

The access point was configured using the following credentials:

| SSID | Password |
| ------------- |-------------:|
| Homeautomation_Hackathon | Password1! |

## DHCP configuration (isc-dhcp-server)
The DHCP service was configured as described in [the tutorial](http://raspberrypihq.com/how-to-turn-a-raspberry-pi-into-a-wifi-router/).

## Fixed IP addresses for IoT devices
In order to bridge the IoT devices into the cloud, it must be possible to assign them fixed IP addresses through the DHCP server. This can be done, by adding the following lines for each device with their respective IP, MAC address and name in the dhcpd configuration file located at `/etc/dhcp/dhcpd.conf`:

```
host Accountant {
    hardware ethernet XX:XX:XX:XX:XX:XX;
    fixed-address 192.168.10.XX;
}
```

The MAC address can be detected, after the initial connection with the access point using the python script by [Canadian Luke](http://askubuntu.com/users/89412/canadian-luke) published at [AskUbuntu.com](http://askubuntu.com/a/553387) showing all current dhcp-leases with their respective MAC addresses. The script can be executed using the alias `lease_report` on our Pi.

After the fixed IP was added to the `dhcpd.conf` file, the Raspberry Pi needs to be rebooted.
