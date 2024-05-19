# Overview

The networking architecture for the saturn-yellow project comprises of two key components an MQTT server and an IoT Blockchain. The MQTT server will be primarily used for transferring controller configuration updates from the PC Software to the M5Core2 remote controller modules. As mentioned in [PC Software](https://github.com/aburo8/ir-remote-saturn-yellow/wiki/2-%E2%80%90-System-Overview#pc-software) the controller configuration contains all of the relevant IR codes to be transmitted when each of the buttons is pressed. It also contains additional contextual information such as the label & colour of each of the controller buttons.

The IoT blockchain will be used to maintain a ledger of all actions executed by each of the remote controllers. Since every controller action is logged as a transaction on the blockchain, smart contracts can then be used to implement parental controls based on the current state of the blockchain.

## Blockchain IoT Network

Blockchain IoT combines the security and transparency of blockchain technology with the vast network of interconnected devices in the Internet of Things (IoT). It enables secure and decentralized communication and data exchange among IoT devices, ensuring data integrity and authenticity. 

The blockchain (or web3) technology which will be utilised in this project is the Ethereum blockchain architecture. The Ethereum main-net is a public blockchain network, where applications interact by exchanging "ether", the currency on the main-net. Interfacing, processing and storing data on the public blockchain networks is a costly and time consuming task. As such many IoT applications utilise private blockchain networks, were only specified devices can access the network. Hybrid approaches utilising both private and public networks are also used in practice, however for the purposes of this project only a private network has been implemented. For this project, a private block chain network (using the Ethereum architecture) will be utilised. The currency on this network is known as ABDEV coin - you may see references to this throughout the codebase. *Note: that this is an arbitary symbol to represent the currency funds on the network. Any name can be selected.* 

A blockchain is immutable, meaning that it cannot be mutated or changed. A user can only add to the chain, they can never remove or modify past blocks. This means that the blockchain can be used to store a "ledger" of all transactions and interactions users have had with the universal remote controllers. One feature of the Smart IR project is that Ethereum smart contracts have been implemented to facilitate control action logging and parental controls.  This network will have a smart contract deployed onto it to facilitate control action logging and parental controls. A smart contract is essentially a program which "runs" on the blockchain. It be automatically triggered if certain transactions are executed on the blockchain. It can also execute transactions and store funds on the blockchain. Smart contracts are written in a language called Solidity. To learn more about smart contracts and web3 in general check out the official documentation.

For the scope of this project, the three parental control options that have been implemented via smart contracts are:

1. Disabling Controls - Individual control buttons can be disabled. For example, if you want to prevent your children from launching the *Netflix* application on the TV, you can disable the Netflix button.

2. Action Timeouts - A control action can be configured to execute after a certain timeout. For example, you can configure the *Off* control to be executed after 5 minutes, to turn off your tv.

3. Control History - Parents can see their control history of each controller from the PC Software. (Sorry kids, the immutable nature of the blockchain means that your parents **WILL** know if you lie about staying up till 1am playing Fortnite!)

### Implementation

Whilst the ESP32 microcontrollers (which drive the M5Core2 devices) are very capable, they do not have the computational power required to sign blockchain transactions efficiently. As such, in IoT blockchain implementations it is common to implement a *"Gateway Node"* which signs the transactions and interfaces with the blockchain. This project has implemented an MQTT Peripheral Gateway which communicates with the M5Core2 devices and facilitates all communication between the controllers, transmitter, blockchain and PC Software. In a large scale application, each Gateway Node would typically have its own address for signing web3 transactions. However, for the purposes of this project, every physical device has been assigned its own address for blockchain interactions. This means that each controller, the transmitter and the PC all have their own addresses and the gateway server is signing the web3 transactions on their behalf. 

The following Network Overview Diagram demonstrates the network -

![Network Overview Diagram](https://github.com/aburo8/ir-remote-saturn-yellow/blob/main/assets/network_overview.png)

The following properties will be stored on the blockchain ledger:

- Action Number (an identifier of which action was executed on the controller)
- Transmitter Payload (IR Code to be transmitted)
- Controller Address 
- Transmitter Address

The smart contracts will process the incoming transactions from the controllers and emit a signal to the relevant transmitter (based on the transmitter signature) to emit the corresponding IR payload. This will result in the control of the associated appliances.

## MQTT Network

To facilitate communication between the M5Core2 Universal Controllers and the PC Software, the MQTT protocol will be used. As mentioned in [PC Software](https://github.com/aburo8/ir-remote-saturn-yellow/wiki/2-%E2%80%90-System-Overview#pc-software) the PC software enables users to configure the configurations for each of their appliances. Once configured this configuration needs to be sent to each of the connected M5Core2 Universal Controllers so users can interact with it.

To facilitate this, the PC Software publishes to the `gateway` topic on the MQTT broker and submits a JSON serialised version of the configuration file. The gateway server subscribes to the `gateway` topic and receives the configuration data. Upon receiving the configuration data, the data is saved on the server (this is done so it can be modified accordingly to enforce parental controls from the solidity smart contract). The gateway then "forwards" the configuration message to the M5Core2 Universal Controllers by publishing to the `configuration` topic, which the controllers are subscribed to. This results in the controllers receiving their updates accordingly. See the Network Overview diagram depicted above in the [Blockchain Implementation](https://github.com/aburo8/ir-remote-saturn-yellow/wiki/4-%E2%80%90-Networking#implementation) section.

The main reason that the Gateway server acts as middleware for controller configuration updates is to enable parental control enforcement when the PC Software is not running. Since the Peripheral Gateway server must run to drive the application, by storing the current configuration state on the server it means that the configuration can be modified and redistributed to the controllers accordingly in order to enforce parental controls.

As demonstrated by the network diagram, MQTT is also used to facilitate the communication interface between the Controllers and the Transmitter. Once again, the Gateway Server acts as middleware for this interaction since to enforce parental controls.

Lastly, the M5Core2 devices publish their blockchain transaction data to the `blockchain` topic, which the Peripheral Gateway is subscribed to. Upon receiving messages from this topic, the provided transaction data is signed accordingly and sent to the blockchain network via a HTTP request.

The protocol message diagram below demonstrates the MQTT Interface between the PC Software, Broker & M5Core2 Controllers.

![MQTT Protocol Message Diagram](https://github.com/aburo8/ir-remote-saturn-yellow/blob/main/assets/protocol_message_diagram_mqtt_v2.png)

***
NOTE:

If you wanted to repurpose this project without the additional blockchain overhead for logging and parental controls, all that you would need to do is change the MQTT topics with the program. The universal remote controllers should be subscribed to receive configuration updates directly from the PC Software. The universal remote controllers should also be configured to publish transmission data directly to the transmitter.
***

## Demonstration Considerations

For the demonstration please note the following -

- In order to minimise hosting costs and networking issues the blockchain network, gateway server and MQTT broker will be hosted locally for the demonstration.
- Since these servers are hosted locally, all of the devices must be on the same local network. This means that you cannot interface with the controllers outside your local network.