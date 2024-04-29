# Project & Scenario Overview
Have you ever lost the remote for your TV at home? Without the remote for the TV, you can't turn it on, adjust the volume or change the channel --the TV is essentially rendered useless. These complications become worse if you own a home theatre system. Home theatres include many different systems that work together, meaning different remotes for the sound, projector, lights and even perhaps the DVD player! With modern day technology and smart home automation, how can this problem be tackled? 

This project seeks to resolve the issue by:

**Retrofitting smart home connectivity to IR receiving appliances by universal Blockchain-powered IR remote controllers operational anywhere within the home network's range.**



# Key Performance Indicators (KPIs)
1. Remote controllers work, using M5Core2's, anywhere within the WiFi network to create blockchain commands for execution and receive configuration updates over MQTT.
2. Blockchain commands are read by nRF52840DK board to transmit specified scan code via IR transmitter. 
3. Configure appliances by reading their existing scan codes using the IR receiver sensor, display this scan code onto a PC GUI.  
4. Immutable logging present on Blockchain and able to be displayed on PC GUI. 
5. Effective use of multiple controllers to control the same IR transmitter, use of orientation to select IR transmission options for different devices. 

#[//]: (5. Effective transmission and control of IR receiving devices by configuration updates over MQTT.)