# App Deployment
-	Create an IBM Bluemix Account (http://www.ibm.com/cloud-computing/bluemix/)
-	Go to the Dashboard
-	Create a new Cloud-Foundary application
  -	You can choose between different programming languages
  -	After you created the application Bluemix will guide you how to develop, deploy (either use an Ecplise addon or CF Command Line Interface) and access the application

# Watson IoT Service
-	Access the Application Menu from you created app
-	No you can add an service or an api
-	In the service section you can find the Internet of Things Platform
-	Now you can see the IoT Platform attached to your application
-	In the IoT Platform Box you can display the credentials
  -	You will need the credentials to subscribe for device information and publish messages from you application

# Add Devices
-	After you opened the IoT Platform you can visit the dashboard
  -	The dashboard shows information about your devices and data received
-	Go to the device section on the left-side and click on add devices
-	Before you can actually add devices you have to create a device profile
  -	The menu navigation will guide you through the process
-	Now you can add a new device
-	After you followed the menu navigation, there will be shown the information about your device
  -	It’s important to save this information (espacally the Token). You will need it to publish data from your device
-	Gratulations! Now you are ready to publish data and subscribe for information to your created device.

#Organisation
To be able to work on the same platform a organisation has to be specified in BlueMix and the Teammembers have to be invited and given needed rights.

Organisation name: HomeAutomation

Departement: dev


>**The following text is *obsolete* as there is no VPN needed to connect the gateway to the platform**
 
#Container
To be able to build a VPN connection from the BlueMix Platform to the client (Raspberry Pi), there has to be a container on the BlueMix Platform with which the client can build the VPN connection. In this container or container group the VPN is build up. Source for the configuration is the BlueMix help for container, which is linked in the sources section.

##Container Configuration

The container is set as seen in the screenshot. A standard [BlueMix image](https://console.ng.bluemix.net/docs/containers/container_images_adding_ov.html#container_images_adding_ov) which supports Java was used with no alterations.


![Container configuration](https://raw.githubusercontent.com/wiki/glasbran/Hackathon---Homeautomation/images/ContainterSettings.JPG)

Now Apps and services can be setup in the container and are reachable via the containers IP. After setting up the VPN a secure connection is provided to the user. This ensures, that the HomeAutomation System is a closed network only reachable from within the network (see graphic in next section).  
#BlueMix VPN Connection to Client
##Introduction
As the Raspberry Pi is connectet to the internet via the University Network. A secure connection has to be put up to connect our client with the Bluemix Platform. Our Setup for the VPN connection is described here. The Bluemix documentation is used as source.

![Architecture with VPN](https://raw.githubusercontent.com/wiki/glasbran/Hackathon---Homeautomation/images/ArchitekturIoT_VPN.jpg)

##Setup

1. [install strongSwan](https://console.ng.bluemix.net/docs/services/vpn/vpn_onpremises.html#onpremises) on the gateway (Raspberry Pi)
2. [configure gateway](https://console.ng.bluemix.net/docs/services/vpn/index.html#gateway) according to your VPN settings
3. [configure IKE-settings](https://console.ng.bluemix.net/docs/services/vpn/index.html)
4. [configure  IPSec-settings] (https://console.ng.bluemix.net/docs/services/vpn/index.html)
5. [connect to SoftLayer-Server (StrongSwan on gateway)](https://console.ng.bluemix.net/docs/services/vpn/index.html)

## Review
During the process of implementing the gateway and connecting the devices, we realized that for basic functionality there is no VPN needed. How the devices connect can be looked up at the pages:
*[Web Application Home Control Center](https://github.com/glasbran/Hackathon---Homeautomation/wiki/Web-Application-Home-Control-Center)
*[Local Device Bridge Implementation](https://github.com/glasbran/Hackathon---Homeautomation/wiki/Local-Device-Bridge-Implementation)
#Sources

https://console.ng.bluemix.net/docs/services/vpn/vpn_overview.html#vpn_overview

https://console.ng.bluemix.net/docs/containers/container_index.html#container_index
