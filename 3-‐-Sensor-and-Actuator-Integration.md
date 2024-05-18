# IR Receiver/Transmitter Module

The Infrared (IR) receiver/transmitter module is a key component of the system and is used for facilitating IR Communication between the IR Controller system and the existing appliances.

![IR Transmitter/Receiver Modules](https://github.com/aburo8/ir-remote-saturn-yellow/blob/main/assets/IR_Transmitter_Receiver.PNG)


## IR Receiver

The IR receiver is one of the primary sensors used within this device. This sensor is used to display received IR commands on the PC Software. The main use case for this sensor is to allow users to easily map existing remote controller scan codes onto the developed universal remote controllers. The type of data which is captured by this sensor is infra-red data. This sensor is integrated into the system via the NRF5280DK board. The IR receiving sensor is connected to the NRF5280DK board. Once IR data has been received, the NRF5280DK will serialize the data into a protocol buffer packet and transmit the packet to the PC software via the onboard USB UART Line. Once received, the data will displayed on the PC software GUI for the user to view the received IR code.

## IR Transmitter

The IR transmitter is used to output the relevant IR signal to control IR receiving appliance devices. The type of data utilized by this peripheral is IR data. The device will receive IR data by reading off the most recent blockchain transactions. Whenever a user initiates a new transaction (by pressing a button on one of the M5Core2 controllers) a smart contract will emit a signal prompting the relevant transmitter to transmit the relevant IO signal. The transmitter is integrated into the system by its connection to a nRF52840DK board. By producing a modulated voltage signal, the required IR signal is transmitted.  

# Accelerometer
![IR Transmitter/Receiver Modules](https://github.com/aburo8/ir-remote-saturn-yellow/blob/main/assets/mpu6886.jpeg)
[[https://github.com/aburo8/ir-remote-saturn-yellow/blob/main/assets/mpu6886.jpeg]]

The MPU6886 accelerometer is used to provide different button layouts on the screen of the M5 core2 by sensing changes in the orientation of the device. The type of data required is a 1Hz, 16-bit data output providing a full 2g scale of the acceleration produced from the x and y axis. The orientation of the device will be measured from this data. The MPU6886 will be integrated with the M5 Core2 using the I2C communication protocol to read the data output produced by the sensor. 