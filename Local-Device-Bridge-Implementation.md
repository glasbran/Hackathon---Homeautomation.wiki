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

The file reads the above mentioned `Bridge/config.js` file and creates `IoTDevice` objects with the correct modules. Those modules are selected based on the `iotDeviceClass` and `platformClass` key within the configuration file. In case further devices and platforms need to be supported, this process has to be modified. After creating the objects and storing them in an array, the application iterates over them and starts the connection process by calling the `IoTDevice.connect()` function on each of them.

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

## Platform module

Currently supported IoT platforms:
* IBM BlueMix, Watson IoT platform

The modules can be found in the `Bridge/platform/` folder. In order to add additional platform modules, one must implement the following functions and emit the specified events, in order to ensure a correct execution of the application.

Function Signatur | Functionality 
--- | ---
`connect(IoTDevice, Configuration)` | This function connect the application to the specified IoT platform. It will hand over a reference to the current object, enabling registration of callback functions. Additionally the configuration file read during startup will be completely handed over to the function, in order to access custom configuration fields.
`publishStatus(IoTDevice._platform, Status)` | This function is used to publish the status of the application to the platform. The new status will be handed over, as well as the reference to the platform object, provided within the `onPlatformConnect` callback.

Event Signature | Functionality
--- | ---
`onPlatformConnect(platformReference)` | Emitted after the platform successfully connected, the platform reference will be stored within the `_platform` variable of the IoTDevice class.
`onPlatformCommand(commandName)` | Emitted after the platform send a command to the device, the commandName will be used to choose the correct behaviour.
`on PlatformDisconnect()` | Emitted after the platform disconnected.


## Device modules

Currently supported IoT devices:
* Belkin Wemo Switch

The modules can be found in the `Bridge/devices/` folder. In order to add additional device modules, one must implement the following functions and emit the specified events, in order to ensure a correct execution of the application.

Function Signatur | Functionality 
--- | ---
`connect(IoTDevice, Configuration)` | This function will connect the application to the IoT device. It hands over a reference to the current object, enabling registration of callback functions. Additionally the configuration file read during startup will be completely handed over to the function, in order to access custom configuration fields.
`toggle(IoTDevice)` | This function toggles the state of the IoT device. A reference to the IoT object is handed over. 
`updateStatus(IoTDevice)` | This function should get the current state of the device and update it through the `IoTDevice.onStateChange()` function.

Event Signature | Functionality
--- | ---
`onDeviceConnected(deviceReference)` | This event will be emitted upon the successful connection to the IoT device. The device reference will be stored within the `_device` variable of the IoTDevice class.
`onDeviceStateChange(value)` | This event will be emitted upon the detection of a changed state. `value` will be used to update the IoT platform.

# Further development
* Completely decouple the IoTDevice class from the currently implemented modules, including allowing non-binary states and including command execution and callbacks into modules
