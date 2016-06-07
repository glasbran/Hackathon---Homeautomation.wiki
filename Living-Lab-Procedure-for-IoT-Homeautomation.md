## User Centric testing ground for the emergence and exploration of new ideas: Home
###  Homeautomation
residential expansion of building automation

* **Target:** control and automate lighting
* Use IBM Bluemix webapp to control lights or electrical Scwitches 
* Call of switches and link is done with a user interface that is mounted in interaction with the Raspberry Pi via Wifi. Raspberry Pi is single board computer that reads the data with from those devices and send them to the IBM Bluemix Webapp. Access on IBM Bluemix Webapp is possible by using smartphone, tablet computer.

##  Connects simultaneous Innovations -and- research processes:IBM Bluemix as IoT platform (PaaS) and Raspberry Pi
###  Bluemix operation: Key rake technologies for running the apps
* OpenStack (1)
* Docker (2)
* Cloud Foundry (3)
* Open Whisk (4)

![IBM Bluemix](https://raw.githubusercontent.com/wiki/glasbran/Hackathon---Homeautomation/images/IBMBluemix.jpg)


###  Raspberry Pi
Single board computer that runs on Linux. The connection with the smart device allows him to collect and send smart device's data via Internet to a webapp (IBM Bluemix IoT platform).

##  Exploration experiment, evaluate ideas, scenarios and concepts in applications from the real world
 * Technical methods and systems in a house established to increase the quality of living
 * Safe and efficient use of energy by using networked and remotely controllable devices, installations and automated processes

###  Scenarios
* In a high power electrical consumption, a safety message can be issued (sensors) and the user can remotely
turn the lights off

### Automation Concept and architecture

lights and switches are compatible with all controllers / central

![Architektur IoT](https://raw.githubusercontent.com/wiki/glasbran/Hackathon---Homeautomation/images/ArchitekturIoT.jpg)

####**Concept and components of the Smart home**

![Concept & Components](https://raw.githubusercontent.com/wiki/glasbran/Hackathon---Homeautomation/images/ConceptComponent.jpg)



##Users are no testers, but actively contribute to co-creation process, develop ideas, innovative concepts and related hardware / software

* Central storage and home far use of Lights / switches  





###Living Lab Process
####Co-creation

* **Problem:** The Lights and other devices on Sockets are left on and the electricity consumption is out of control
* **Needs:** ability to switch the lights and other Devices on socket home far anywhere
* **Idea:** Homeautomation

#### Exploration
* **Set-up a test Platform:** IBM Bluemix
* **Initiating a test phase:** collect the Technology devices (Lights, Switches, link) and find a way to create a connection with the IBM Bluemix Platform. A Raspberry Pi will be use as a bridge component between the Technology devices and the Test Platform
* **Use of technology:**  Live Scenarios
  * Control of Lights
     * turn on WeMo Switch automatically at sunset
     * automatically turn off your lights when it is time for bed
     * toggle on/off WeMo Switch when you arrive at/leave home  
     * every day at (time) turn the lights on/off
     * turn on (porch) lights when I get close to home
     * turn on the lights when I wake up
     * lamps adjust their brightness dependent on the environmental light conditions automatically
   * Energy Saving
     * log electricity usage (on/off)
     * WeMo notifications (alert if certain energy amount is exceeded)
     * turn a device off after its energy costs more than $... (a day)
     * remind yourself to cut back on electricity when your monthly power usage increases
**Communication**
   * Google
     * use (Google) calendar to log when lights are turned on/off
     * monitor daily cost rise (via Mail)
     * track my WeMo bulb usage in Google drive
   * Alexa 
     * Alexa: trigger turn on the lights
     * Alexa: bedtime, turn off WeMo light switches 

###### Other Services
     * Baby monitor alerts the parent via push notification on smartphone
     * smoke detectors send alterts via push notification on inhabitants smartphone 
     * sensors measure limit values (emissions) in the air and alert if necessary
     * automatically adjustment of heating and air condition with respect to outside temperature
     * connected door bell and possibility to open door remotely via smartphone
     * shutters close automatically in the evening when nobody is at home or goes to bed and open in the morning if person wakes up (alarm goes on)









* **Exploration result analysis and conclusion:** the House can be initially controlled with the use of the various objects (device technology and Raspberry) 

#### Experimentation
* **Set-up of Living Lab:** there are many devices like Switches and Link functioning in a house’s room.All the devices were mounted. The bulbs were mounted on the table lamp. The table lamps were plugged to the sockets and the switch of the table lamp has been pressed to “on”. Then the testers are sure that all the devices are functioning normally and you can start to test. 
* **Test of the Soft- and hardware:** turning on and off of the devices with the user Interface. During that moment there is an interaction between the smart devices (Switches and link), the Raspberry Pi, the Bluemix Platform and the user interface
* **Collect Data from tested Soft- and hardware:** no data will be collected in this project. We can take a common example: The errors logs can be collected

#### Evaluation
* **Validation of Living Lab results:**
The test was successfull! 

* **Analysis of the collected Data at the implementation Phase:**
There will be no analysis of the collected data from the implementation phase in this project.

* **Making Conclusion about the hole process:**
Home devices can be automated. With the Homeautomation the power consumption will be better controlled by inserting the smart device. They can be turned on / off from anywhere. You may also save money


 


