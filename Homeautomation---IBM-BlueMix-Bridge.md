This page documents the application running on the local Raspberry Pi, enabling the connection between the Homeautomation devices and the IBM BlueMix platform.

# Helper Libraries
Due to the reduced scope of this project, the re-use of previously developed home control applications is required. Unfortunately there has not been any endavour to bridge Homekit enabled devices into the IBM BlueMix cloud platform. However there has been projects, trying to control different devices without the need of a smartphone. We will use their skeleton to collect the data and provide an interface to control the devices.

In the upcoming chapter we will present libraries we found, collected and finally evaluated for their applicability.

## Wemo
[Python Control](https://github.com/iancmcc/ouimeaux)
Supports: WeMo Switch, Light Switch, Insight Switch and Motion

[Wemo Java Server](https://sites.google.com/site/mppsuite/downloads/wemoserver-java)
Supports: Unknown

[Wemo Client](https://github.com/timonreinhard/wemo-client)
Supports: Wemo Switch, Wemo Motion, Wemo Insight Switch, Wemo Maker, Wemo Link, Wemo LED Bulb, OSRAM Lightify Flex RGBW, OSRAM Lightify Tunable White (untested), OSRAM Gardenspot Mini RGB (untested), Wemo Light Switch

[Belkin Wemo SDK for iOS and Android](http://developers.belkin.com/wemo/sdk)
Supports: Unknown

[WEMO WITHOUT A SMARTPHONE](http://hackaday.com/2013/02/23/wemo-without-a-smartphone/)
Supports: Wemo Switch

[Script to control Belkin WeMo #1](http://wemo.forumatic.com/viewtopic.php?f=2&t=5)
[Script to control Belkin WeMo #2](http://moderntoil.com/?p=839&cpage=1)
Supports: Wemo Switch (untested)

[Raspberry Pi WEMO Control Center](http://www.instructables.com/id/Raspberry-Pi-WEMO-Control-Center/?ALLSTEPS)
Supports: Wemo Light & Plug switches

# Technical implementation
The bridge application will be developed as a NodeJS 6 application. In order to gather data and control the devices, [Timon Reinhard's Wemo Client](https://github.com/timonreinhard/wemo-client) will be used. To move the data onto the BlueMix platform and receive events, IBM provides a well documented [NodeJS package](https://github.com/ibm-watson-iot/iot-nodejs). Both were installed following their respective tutorial.

# Setup
The client is written in [node.js](https://nodejs.org/) and contains the following files, which are defined in the following pages:

**Bridge:**

`IoTDevice.js`

`server.js`

**Platform:**

`bluemix.js`

**Device:**

`wemo.js`

## Bridge
The classes and functions of the bridge manage the Smart Wemo devices which are used in the Smart Home System.

# Server
The `server.js` starts the connection to the devices and to the bluemix platform using the class `IoTDevice.js`.

```javascript
 22         switch(deviceConfig.iotDeviceClass) {
 23             case "WEMO":
 24                 DeviceModule = require("./devices/wemo.js");
 25                 break;
 26             default:
 27                 console.log("Unknown device class: " + deviceConfig.iotDeviceClass);
 28                 break;
 29         }
 30
 31         switch(deviceConfig.platformClass) {
 32             case "BLUEMIX":
 33                 PlatformModule = require("./platform/bluemix.js");
 34                 break;
 35             default:
 36                 console.log("Unknown platform class: " + deviceConfig.platformClass);
 37                 break;
 38         }
 39
 40         devices.push(new IoTDevice(deviceConfig, DeviceModule, PlatformModule));
 41     }
```

# IoT Device

The `IoTDevice.js` class provides the functions to connect to the Wemo devices and request as well as changing their status.

## Platform

# BlueMix

The `bluemix.js` module provides functions to connect a IoTDevice to the BlueMix platform.

```javascript
 1 // This module contains helper functions to connect a device to the IBM Bluemix platform
  2
  3 // Events will be emitted to "onPlatformConnect" "onPlatformDisconnect" and "onPlatformCommand"
  4
  5 // @param config: The configuration for the platform, containing at least the keys "type", "id" and "token", as defined by BlueMix.
  6 exports.connect = (that, config) => {
  7     console.log("Connecting " + config.platformId + " to BlueMix platform...");
  8
  9     const Client = require("../lib/iot-nodejs");
 10
```
The following lines provide the variables to connect to the platform. The constant `org` defines the organisation id given by BlueMix. Constant `authMethod` defines the authorization method defined by BlueMix. 
```javascript
 11     const org = "awwf5o";
 12     const authMethod = "token";
 13 //    const logLevel = "trace";
 14
 15     var platformConfig = {
 16         "org" : org,
 17         "id" : config.platformId,
 18         "type" : config.platformDeviceType,
 19         "auth-method" : authMethod,
 20         "auth-token" : config.platformToken
 21     };
 22
```
In the following lines, the device client is registered using the IBM library. After the connection is setup, the  events `connect`, `command` and `disconnect` subscribed.
```javascript
 23     var deviceClient = new Client.IotfDevice(platformConfig);
 24     deviceClient.connect();
 25     deviceClient.log.setLevel(logLevel);
 26
 27     deviceClient.on('connect', () => { that.onPlatformConnect(deviceClient); } );
 28     deviceClient.on('command', (commandName, format, payload, topic) =>  that.onPlatformCommand(commandName));
 29     deviceClient.on('disconnect', that.onPlatformDisconnect.bind(that));
 30 }
 31
```
After a status change, the status will be published to the BlueMix platform
```javascript
 32 // Using the "deviceClient", the "status" will be published to the BlueMix platform
 33 exports.publishStatus = (deviceClient, status) => {
 34     deviceClient.publish("status",
 35                          "json",
 36                          JSON.stringify(status));
 37 }
```

## Device

# Wemo

The Wemo module

```javascript
  1 // This module contains helper functions to connect to Belkin Wemo devices.
  2
  3 // Events will be emitted to "onDeviceConnect" and "onDeviceStateChange"
  4
  5 // @param config: The configuration, containing at least the key 'iotDeviceIP'
  6 exports.connect = (that, config) => {
  7     var Wemo = require('wemo-client');
  8     var wemo = new Wemo();
  9
 10     // The following while-loop + variables is a port scanner, determining which port is currently used by the wemo device
 11     var net = require('net');
 12
 13     // Only documented in the 49152-5 range, but extending the range due to prototyping nature of this project
 14     var start = 49150;
 15     var end = 49160;
 16     var timeout = 2000;
 17
 18     while (start <= end) {
 19
 20         var currentPort = start;
 21
 22         (function(currentPort) {
 23             console.log('Checking: ' + currentPort);
 24             var s = new net.Socket();
 25
 26             s.setTimeout(timeout, function() {
 27                 // console.log("Timeout on port " + currentPort);
 28                 s.destroy();
 29             });
 30
 31             s.connect(currentPort, config.iotDeviceIP, function() {
 32                 console.log('OPEN: ' + currentPort);
 33                 // Connect to device
 34                 console.log("Loading device...");
 35                 wemo.load("http://" + config.iotDeviceIP + ":" + currentPort + "/setup.xml", (deviceInfo) => {
 36                     console.log("Wemo Device found: " + deviceInfo.friendlyName);
 37
 38                     var client = wemo.client(deviceInfo);
 39                     that.onDeviceConnect(client);
 40                     client.on('binaryState', (value) => { that.onDeviceStateChange(value); });
 41                     client.on('error', (err) => { console.log(err); });
 42                 });
 43             });
 44
 45             s.on('error', function(e) {
 46                 // silently catch all errors - assume the port is closed
 47                 s.destroy();
 48             });
 49         })(currentPort);
 50
 51         start++;
 52     }
 53 }
 54
 55 exports.toggle = (that) => {
 56     if(that._device && that._status.state != -1) {
 57         var newState = (that._status.state == 1 ? 0 : 1);
 58         console.log("New state: " + newState);
 59         that._DeviceModule.updateState(that);
 60         that._device.setBinaryState(newState);
 61     } else {
 62         console.log("Unable to toggle state");
 63     }
 64 }
 65
 66 exports.updateState = (that) => {
 67     if(that._device) {
 68         that._device.getBinaryState((err, state) => {
 69             if(err) {
 70                 console.log("Unable to update state: " + err);
 71             } else {
 72                 that.onDeviceStateChange(state);
 73             }
 74         });
 75     }
 76 }
```