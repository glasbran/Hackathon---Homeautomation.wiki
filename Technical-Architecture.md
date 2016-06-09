This page will give a brief overview of the general technical architecture proposed and executed during the Hackathon. During the initial breefing on the objective of this project, we were handed [a couple of devices](./Product-Description-and-Criticism). 

As shown on [this wiki page](./Product-Description-and-Criticism), we struggled due to the reason, that the provided devices were using proprietary protocols in order to communicate with their respective app and the -closed source- [HomeKit standard provided by Apple](http://www.apple.com/de/ios/homekit/). Additionally most device vendors offer different incompatible cloud solutions enabling the users only to control the devices of a single respective brand to be controlled from the web.

![Architektur IoT](https://raw.githubusercontent.com/wiki/glasbran/Hackathon---Homeautomation/images/ArchitekturIoT.jpg)

In order to create a universal cloud platform, enabling users to control their home automation devices from a single web hosted interface, we decided to propose an architecture consisting of a local bridge application, running on a low cost Raspberry Pi. This always-on device would allow us, to exchange data between the platform and our IoT devices at home.

[A Wifi-Dongle was attached to the Raspberry Pi](./Raspberry-Pi-Preparation), enabling him to manage the WLAN network. This decision simplified the discovery and connection to the Smart Devices without interference from environmental factors like other device within the network. Additionally the Pi provided Internet access through his ethernet interface.

The Pi was running [a NodeJS application](./Local-Device-Bridge-Implementation) handling local device management as well as connectivity to the cloud platform over the internet. A modular approach allows easy extension for additional devices as well as cloud platforms.

During our Hackathon the IBM BlueMix platform [was used](./IBM-BlueMix-Platform-Preparation) in order to provide IoT Device Management capabilities through the IBM Watson IoT Platform. On top of that [a Java based](./Web-Application-Home-Control-Center) web application hosted on the BlueMix platform offered the ability to read and manipulate the states of our devices.

For further information please consult the additional Wiki pages linked with this article or scan through the code directly.