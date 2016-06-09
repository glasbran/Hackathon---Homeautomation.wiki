The IBM Watson IoT Platform uses MQTT for the communication between the devices and the platform and between the platform and the applications. Every device in the platform has three channels (commands, events and status) where the physical devices and applications can subscribe and publish to.

![MQTT Communication Ways](https://raw.githubusercontent.com/wiki/glasbran/Hackathon---Homeautomation/images/MQTTCommunicationWays.jpg)

# Bidirectional communication in our use case
 
In our show case the smart switches (resp. the raspberry pi as gateway for the switches) subscribe for commands and the application subscribe for events and status changes. When a switch status gets changed manually the switch publishes an event with the message “switch turned on/ off” to the respective device channel of the message broker. The message broker sends this information to our application because it is subscribed for events of the respective smart switch. As a result the web site of the application shows the new status of the smart switch.

The direction from the application to the device works the same way. After a user pushes the toggle button on the website, the application publishes a command with the message “toggle” to the respective device channel of the message broker. The message broker sends the command to the application which is subscribed to commands from the smart switch. After the smart switch read the message the status switches from on to off or from off to on.
