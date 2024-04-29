# Overview

The networking architecture for the saturn-yellow project comprises of two key components an MQTT server and an IoT Blockchain. The MQTT server will be primarily used for transferring controller configuration updates from the PC Software to the M5Core2 remote controller modules. As mentioned in [PC Software](https://github.com/aburo8/ir-remote-saturn-yellow/wiki/2-%E2%80%90-System-Overview#pc-software) the controller configuration contains all of the relevant IR codes to be transmitted when each of the buttons is pressed. It also contains additional contextual information such as the label & colour of each of the controller buttons.

The IoT blockchain will be used to maintain a ledger of all actions executed by each of the remote controllers. Since every controller action is logged as a transaction on the blockchain, smart contracts can then be used to implement parental controls based on the current state of the blockchain.

## MQTT Network

To facilitate communication between the M5Core2 Universal Controllers and the PC Software, the MQTT protocol will be used. MQTT [MQTT protocol justification]. As mentioned in [PC Software](https://github.com/aburo8/ir-remote-saturn-yellow/wiki/2-%E2%80%90-System-Overview#pc-software) the PC software enables users to configure the configurations for each of their appliances. Once configured this configuration needs to be sent to each of the connected M5Core2 Universal Controllers so the users can interact with it. To facilitate this, the PC Software subscribes to the `configuration` topic on the MQTT broker and submits a JSON serialised version of the configuration file. The M5Core2 Universal Controllers then subscribe to this `configuration` topic and receive the configuration updates accordingly.

The protocol message diagram below demonstrates the MQTT Interface between the PC Software, Broker & M5Core2 Controllers.

![MQTT Protocol Message Diagram](https://github.com/aburo8/ir-remote-saturn-yellow/blob/main/assets/protocol_message_diagram_mqtt_v2.png)

## Blockchain IoT Network

Blockchain IoT combines the security and transparency of blockchain technology with the vast network of interconnected devices in the Internet of Things (IoT). It enables secure and decentralized communication and data exchange among IoT devices, ensuring data integrity and authenticity. 

Within the context of the problem the blockchain ledger will store all of the actions executed by the users on the M5Core2 universal remote controllers. This transaction ledger is then used to implement the parental controls via smart contracts.

Each transaction will contain the following properties:

- controller signature
- transmitter signature
- transmitter payload

The smart contracts will process the incoming transactions from the controllers and emit a signal to the relevant transmitter (based on the transmitter signature) to emit the corresponding IR payload. This will result in the control of the associated appliances.

The high level block chain architecture can been seen in the diagram below -

[DIAGRAM HERE]