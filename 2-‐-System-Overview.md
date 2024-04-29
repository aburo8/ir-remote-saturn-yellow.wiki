# Hardware Architecture
[[https://github.com/aburo8/ir-remote-saturn-yellow/blob/main/assets/hardware_architecture.png]]

## DIKW Pyramid
[[https://github.com/aburo8/ir-remote-saturn-yellow/blob/main/assets/dikw_pyramid.png]]
# DK Board
- Acts as IR Receiver/Transmitter Unit

## IR Transmitter
- Connected to DK board
- Used to transmit IR packets to appliances
[[https://github.com/aburo8/ir-remote-saturn-yellow/blob/main/assets/IR_transmitter.png]]

## IR Receiver
- Receives incoming IR packets to display on the PC GUI.
- Purpose is for testing & mapping existing appliance controllers.

[[https://github.com/aburo8/ir-remote-saturn-yellow/blob/main/assets/IR_receiver.png]]

# WIFI M5Core2 Remote Controls
[[https://github.com/aburo8/ir-remote-saturn-yellow/blob/main/assets/m5_Core2_flowChart.png]]
- 2 of them in the network
- Receive configuration files via MQTT using PC software
- Write transactions to block chain when buttons are pressed
- Running ZephyrOS

# PC Software
- Python based PC GUI
- Interfaces with Blockchain & MQTT etc
- Allows users to configure appliances