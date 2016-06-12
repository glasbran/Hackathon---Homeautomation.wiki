The application is the control central for the smart home devices and the interface the users.
For connecting to the the smart home devices which are configured in the Watson IoT service, the application uses a beta state IBM MQTT interface. The application subscribes for updates for state updates of the iot devices and is able to send commands (e.g. "turn the switch on").

A guidline how to create an application and the iot platform your will find in the [Platform Preperation](../wiki/Platform-Preperation) section.

# Connect the application with the devices
There is great guide from IBM with code examples how you can subscribe to your devices and publish events, commands and status updates:
[IBM Watson IoT API Guide] (https://docs.internetofthings.ibmcloud.com/de/applications/libraries/java.html)


# Link to the control center
http://hhzha.mybluemix.net/HomeAutomationHHZ/
  
# Application Credentials
These credentials are needed to connect the application to the smart home devices.

```JSON
{
  "iotf-service": [
    {
      "name": "Internet of Things Platform-d4",
      "label": "iotf-service",
      "plan": "iotf-service-free",
      "credentials": {
        "iotCredentialsIdentifier": "a2g6k39sl6r5",
        "mqtt_host": "awwf5o.messaging.internetofthings.ibmcloud.com",
        "mqtt_u_port": 1883,
        "mqtt_s_port": 8883,
        "base_uri": "https://awwf5o.internetofthings.ibmcloud.com:443/api/v0001",
        "http_host": "awwf5o.internetofthings.ibmcloud.com",
        "org": "awwf5o",
        "apiKey": "a-awwf5o-bapcimuww5",
        "apiToken": "2?!QM2yFZTD1@YiA8V"
      }
    }
  ]
}
```