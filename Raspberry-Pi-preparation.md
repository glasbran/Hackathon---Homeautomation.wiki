This page explains the preparations done on the Raspberry Pi, in order to setup the environment.

# OS Installation
The operating system Raspbian was chosen to be used in this project. The system was installed on on a fresh FAT32 formatted Samsung SDHC card with a capacity of 8GB. The latest build (as of 5th of June 2016) from [raspberrypi.org](https://www.raspberrypi.org/downloads/raspbian/) was used. The "command line" installation process described [here](https://www.raspberrypi.org/documentation/installation/installing-images/mac.md) was used in order to finalise the initial setup.

# Basic OS configuration
Initially an `apt-get update & apt-get upgrade` was performed, followed by installing the following essential packages:
* tmux
* vim
* wget
* git
Afterwards the ssh daemon was configured to allow public/private key authentication and the password of the `pi`-user was changed to `Password1!`. Since this is a demo environment, this weak and publicly available password is good enough. For production use, this should be changed to a public/private key only authentication.

