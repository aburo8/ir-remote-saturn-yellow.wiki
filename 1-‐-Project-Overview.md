# Project & Scenario Overview
Have you ever lost the remote for your TV at home? Without the remote for the TV, you can't turn it on, adjust the volume or change the channel --the TV is essentially rendered useless. These complications become worse if you own a home theatre system. Home theatres include many different systems that work together, meaning different remotes for the sound, projector, lights and even perhaps the DVD player! With modern day technology and smart home automation, how can this problem be tackled? 

This project seeks to resolve the issue by:

**Retrofitting smart home connectivity to IR receiving appliances by universal Blockchain-powered IR remote controllers operational anywhere within the home network's range.**



# Key Performance Indicators (KPIs)
1. Remote controllers work, using M5Core2's, anywhere within 3-meter radius of the WiFi network (mobile hotspot) to create blockchain commands for execution and receive configuration updates over MQTT.
2. Commands are received by the transmitter M5Core2 to transmit a specified IR Code. The operation occurs within 2 seconds of button press from the remote controller.
3. Configure appliances by reading their existing scan codes using the IR receiver sensor, display this scan code onto a PC GUI, operation is 90% accurate at correctly reading scan codes.
4. Immutable logging present on Blockchain and able to be displayed on PC GUI and refreshed automatically to be displayed in 30 seconds following a button press.
5. Effective use of multiple controllers to control the same IR transmitter, use of orientation to select IR transmission options for different devices. Orientation change on M5Core2 touchscreen is sensed and changed within one second.


# Project Configurability and Field Deploying Plan 
Various measures have been implemented to ensure that the project is easily reconfigurable. If this project was to be deployed in a production environment, the following changes need to be made:
* MQTT broker is to be externally hosted on a cloud service
* Currently used Blockchain architecture can be switched to a hybrid public/private Blockchain architecture. 
* WiFi needs to be re-configured to home network.
* Blockchain smart contract to be re-configured for multiple home devices

 