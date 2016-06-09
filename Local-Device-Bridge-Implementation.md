This page documents the application running on the local Raspberry Pi, enabling the connection between the Homeautomation devices and the IBM BlueMix platform.

# Helper Libraries
Due to the reduced scope of this project, the re-use of previously developed home control applications is required. Unfortunately there has not been any endavour to bridge Homekit enabled devices into an IoT platform. However there has been projects, trying to control different devices without the need of a smartphone. We will use their skeleton to collect the data and provide an interface to control the devices.

Name & Link | Language | Supported Devices
--- | --- | ---
[Ouimeaux](https://github.com/iancmcc/ouimeaux) | Python  | WeMo Switch, Light Switch, Insight Switch and Motion
[Wemo Java Server](https://sites.google.com/site/mppsuite/downloads/wemoserver-java) | Java | Unknown
[Wemo Client](https://github.com/timonreinhard/wemo-client) | NodeJS | Wemo Switch, Wemo Motion, Wemo Insight Switch, Wemo Maker, Wemo Link, Wemo LED Bulb, OSRAM Lightify Flex RGBW, OSRAM Lightify Tunable White (untested), OSRAM Gardenspot Mini RGB (untested), Wemo Light Switch
[Belkin Wemo SDK](http://developers.belkin.com/wemo/sdk) | iOS & Android | Unknown
[WEMO WITHOUT A SMARTPHONE](http://hackaday.com/2013/02/23/wemo-without-a-smartphone/) | Python | Wemo Switch
[Script to control Belkin WeMo #1](http://wemo.forumatic.com/viewtopic.php?f=2&t=5) | Bash Shell | Wemo Switch (untested) 
[Script to control Belkin WeMo #2](http://moderntoil.com/?p=839&cpage=1) | Bash Shell | Wemo Switch (untested)
[WEMO Control Center](http://www.instructables.com/id/Raspberry-Pi-WEMO-Control-Center/?ALLSTEPS) | Python | Wemo Light & Plug switches

Due to the biggest support and best documentation, we decided to use [Timon Reinhards Wemo Client](https://github.com/timonreinhard/wemo-client).

# Technical implementation
The bridge application was developed as a NodeJS 6 application. During development the extensability was always kept in mind, therefore a very modular approach was chosen, motivating other people, to contribute additional modules in order to expand the functionality of this application further.

After installing NodeJS V.6 and cloning this repository, the application can be started using the following command: `node Bridge/server.js`. The application consists of several parts, which will be presented in the following subsections.

To move the data onto the BlueMix platform and receive events, IBM provides a well documented [NodeJS package](https://github.com/ibm-watson-iot/iot-nodejs). This module and the library chosen above were installed following their respective tutorial.

## Configuration

The application uses a JSON formatted configuration file, which is loaded during startup. It was designed, following the design principal of an easily extensible application. The file is located at `Bridge/config.json`. It has the following basic format:

```JSON
[
    {
        "iotDeviceClass": "SUPPORTED DEVICE CLASS",
        "iotDeviceName": "Belkin Switch 1",
        [...]
        [Additional IoT Device related settings, dependent on the device class and its implementation]
        [...]
        "platformClass": "SUPPORTED PLATFORM CLASS",
        [...]
        [Additional IoT Platform related settings, dependent on the device class and its implementation]
        [...]
    },
    {
        [...]
        [Indefinit additional devices]
        [...]
    }
```

In order to avoid colissions with other module implemenations, platform settings should always start with "platform" and device settings should always start with "iotDevice". A list of all currently supported device an platform classes is given below in the respective sections.

## Main File
The central point of execution is the `Bridge/server.js` file. It acts as 'Main Class' and will be executed in order to start the service.

The file reads the above mentioned `Bridge/config.js` file and creates `IoTDevice` objects with the correct modules. Those modules are selected based on the `iotDeviceClass` and `platformClass` key within the configuration file. After creating the objects and storing them in an array, the application iterates over them and starts the connection process by calling the `IoTDevice.connect()` function on each of them.

Future additions might include a local webinterface provided by the NodeJS application in order to simplify device configuration.

## IoTDevice Class

The `Bridge/IoTDevice.js` class provides a unified interface for the connection to the IoT platform as well as device depending on the loaded module. During the construction of the object, it gets the respective module handed over together with its specific configuration, defined as part of the `Bridge/config.js`.

The following signatures are available:
```javascript
class IoTDevice {

    // Constructor with configuration parameters, in order to connect with platform and device
    // @param config: A JSON configuration, as required by the device and platform modules.
    // @param device: The IoT device module suitable for this object.
    // @param platform: The IoT platform module suitable for this object.
    constructor(config, DeviceModule, PlatformModule);

    // This function will connect the application with the platform first. After connecting to the platform, the device will be connected upon the onPlatformConnected event
    connect();
    
    // This function will connect the application with the configured device
    connectDevice();

    // This function will be called, after the device was connected
    // @param iotDevice: The connected device, which will be stored in the _device variable of the object
    onDeviceConnect(iotDevice); 

    // This function will be called, after the state of the device changed. It will update its state on the platform as well.
    // @param value: The new value of the device
    onDeviceStateChange(value);
    
    // This function will connect the device to the IoT platform, specified by the loaded module
    connectPlatform();

    // This function will be called, after the application was connected to the IoT platform
    // @param iotPlatform: A reference to the connected IoT platform, stored within the _platform variable of this object
    onPlatformConnect(iotPlatform);

    // This function will be called, when the application received a command for the device
    // @param command: The received command
    onPlatformCommand(command);

    // This function will be called, if the connection between the application and the IoT platform was disconnected
    onPlatformDisconnect(); 

    // This function sets the status and publishes it to the IoT platform, if available.
    // @param connected: Indicated if the IoT device is currently connected to the application
    // @param state: Gives the current state of the IoT device, -1 if unknown
    setStatus(connected, state); 
}
```

## Platform modules

Currently supported IoT platforms:
* IBM BlueMix, Watson IoT platform

In order to add additional platform modules, one must implement the following functions and emit the specified events, in order to ensure a correct execution of the application.

Function Signatur | Functionality 
--- | ---
`connect(IoTDevice, Configuration)` | This function will hand over a reference to the current object, enabling registration of callback functions. Additionally the configuration file read during startup will be completely handed over to the function, in order to access custom configuration fields.
`publishStatus(IoTDevice._platform, Status)` | This function is used to publish the status of the application to the platform. The new status will be handed over, as well as the reference to the platform object, provided within the `onPlatformConnect` callback.

Event Signature | Functionality
--- | ---
`onPlatformConnect(platformReference)` | Emitted after the platform successfully connected, the platform reference will be stored within the `_platform` variable of the IoTDevice class.
`onPlatformCommand(commandName)` | Emitted after the platform send a command to the device, the commandName will be used to choose the correct behaviour.
`on PlatformDisconnect()` | Emitted after the platform disconnected.


## Device modules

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
