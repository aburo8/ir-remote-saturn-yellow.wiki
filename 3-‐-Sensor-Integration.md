# IR Receiver
The IR receiver is being used to display received IR commands on the PC Software. The main use case for this sensor is to allow users to easily map existing remote controller scan codes onto the developed universal remote controllers. 

# IR Transmitter
The IR transmitter is used to output the IR signal to control IR receiving devices. The type of data required is the pattern of data to be encoded into an infrared signal. This is used alongside the IR receiver to verify the correct IR signal is being produced. 

# Accelerometer
The accelerometer is used to provide different button layouts on the screen of the M5 core2 by sensing changes in the orientation of the device. The type of data required is the full 2g scale of the acceleration produced from each axis. The LIS3DH will be integrated with the M5 Core2 via I2C communication protocol. 