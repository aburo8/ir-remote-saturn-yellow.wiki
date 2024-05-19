# Hardware Architecture
The hardware architecture involves using MQTT for configuring multiple remote controllers within a shared WiFi network, then adding Blockchain smart contracts to trigger transmission of the signal via an IR transmitter. The M5Core2 devices publish their blockchain transaction data to the blockchain topic, which a Peripheral Gateway is subscribed to. Upon receiving messages from this topic, the provided transaction data is signed accordingly and sent to the blockchain network via a HTTP request. To trigger transmission of the IR scan code, the Peripheral Gateway communicates via MQTT to the transmitter (powered by another M5Core2).

Each remote controller's button layout is customizable for universal remote-control capabilities, allowing different commands to be triggered based on button presses and remote orientation. An infrared scan code receiver verifies the accurate transmission of IR signals, which is then displayed on PC software. The IR receiver is also able to be used to map existing appliance remote controller buttons to into the universal remote control. This architecture supports multiple controllers operating simultaneously across devices within the same WiFi network. The system is designed to work with the NEC IR protocol for the within the scope of this project.  

[[https://github.com/aburo8/ir-remote-saturn-yellow/blob/main/assets/hardware_architecture2.png]]

## DIKW Pyramid
The DIKW pyramid figure below provides a scenario for which the system can operate within. 

[[https://github.com/aburo8/ir-remote-saturn-yellow/blob/main/assets/dikw_pyramid.png]]


# nRF52840DK Board
The nRF52840DK board will operate the IR receiver and the IR transmitter. Scan codes received from the IR receiver are processed and shown on the PC software for verification. Following a button press on any of the M5Core2 universal controllers, a block chain transaction is created and a smart contract is executed, prompting the nRF52840DK transmitter board to emit the relevant IR signal using the IR transmitter. See [Blockchain IoT Section](https://github.com/aburo8/ir-remote-saturn-yellow/wiki/4-%E2%80%90-Networking#blockchain-iot-network) for further details.

[[https://github.com/aburo8/ir-remote-saturn-yellow/blob/main/assets/IR_transmitter.png]]

[[https://github.com/aburo8/ir-remote-saturn-yellow/blob/main/assets/IR_receiver.png]]

# WIFI M5Core2 Remote Controls
Two M5Core2's are used as remote controllers to demonstrate operation of multiple devices working within the same WiFi network. When a button is pressed on the screen of the M5Core2, a Blockchain command is added for execution (this command is subsequently read by the nRF52840DK board). For universal functionality, each button on the screen of the M5Core2 can be customized using MQTT, and multiple buttons can be selected by changing the orientation of the device (using the LIS3DH accelerometer). The M5Core2 will operate using Zephyr RTOS.

[[https://github.com/aburo8/ir-remote-saturn-yellow/blob/main/assets/m5_Core2_flowChart.png]]

_Note: it is assumed that the controllers are all on the same network, specifically the UQ Network since they must all access the UQ MQTT broker. In practice if MQTT broker was externally hosted the controllers would not need to be on the same network._

# PC Software
The main purpose of the PC GUI is for scan code verification and customization of the button layout used on the M5Core2 remote controllers. Scan codes received on the IR receiver will be displayed on the PC GUI. The button layout (including button colors, which orientation will display what button and naming of button layout) will also be configured on the PC GUI and transmitted over MQTT. This customization provides the universal functionality of the system so that different appliances can be configured, and their commands can be uploaded onto the remote. The Blockchain transaction history read by the PC software will display an immutable history log of button presses performed on each remote controller. 

Here is a screenshot of our complete Graphical User Interface -

[[https://github.com/aburo8/ir-remote-saturn-yellow/blob/main/assets/gui_progress_1.PNG]]

[[https://github.com/aburo8/ir-remote-saturn-yellow/blob/main/assets/blockchain_trans.png]]

[[https://github.com/aburo8/ir-remote-saturn-yellow/blob/main/assets/Scan_trans.png]]