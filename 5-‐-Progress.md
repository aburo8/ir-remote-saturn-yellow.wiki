This page is a timeline of the progress towards the project.

23/04/2024 - Project Assigned
- Confirmed project scope
- Completed initial GUI design
- Determined rough KPI's

27/04/2024 - Completed Project Milestone Documentation
- Configured project WIKI pages.
- Developed project documentation

28/04/2024 - Initial Progress for Milestone
- Wrote initial GUI code
- Working Micropython on M5Core2

![Initial GUI on PC Software](https://github.com/aburo8/ir-remote-saturn-yellow/blob/main/assets/gui_progress_1.PNG)

05/05/2024
- Created basic touch-screen layout with buttons, including title and label for buttons on M5Core2
- Buttons screen change color with orientation change on M5Core2
- Button presses implemented to print message to serial with button debouncing on M5Core2
- Buttons presses print different message based on orientation and button number on M5Core2
- Implemented button debouncing touch screen on M5Core2
- Initialized IR receiver using ZephyrOS on nrf52840DK board

![Initial IR remote screen](https://github.com/aburo8/ir-remote-saturn-yellow/blob/main/assets/Initial_ir_remote_screen2.png)

11/05/24
- Added functionality to read JSON file to change title, button color and label based on orientation of device on M5Core2
- Working NEC IR scan code receiving and decoding on nrf52840DK board
- Initialized IR transmitter code
- Working application configuration on GUI. Functionality to add appliance and switch names
- Working color selector on GUI
- Working orientation selection on GUI 
- Created transmission thread and queue for code functionality for IR transmitter and receiver on ZephyrOS
- JSON serialization of user selected configuration complete
- Added numerous functionalities to GUI, including: appliance deletion, saving to disk, app icons, RGB to hex conversion


18/05/24
- Added functionality to receive JSON file over MQTT from PC GUI software to update configuration on M5Core2
- Added functionality to send IR code following button press over MQTT on M5Core2
- Created Arduino code used for testing IR transmitter and receiver to verify operation of PC GUI
- Added functionality to connect to specified WiFi network on M5Core2
- Added functionality to save configuration updates to file on M5Core2
- Added functionality to save configuration through power cycles
- Updated transmitter logic and MQTT handling within GUI 
- Updated MQTT broker configuration and added authentication with password and username

20/05/24
- See Poster for final progress