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

05/05/2024
- Created basic touch-screen layout with buttons, including title and label for buttons on M5Core2
- Buttons screen change color with orientation change on M5Core2
- Button presses implemented to print message to serial with button debouncing on M5Core2
- Buttons presses print different message based on orientation and button number on M5Core2
- Implemented button debouncing touch screen on M5Core2

11/05/24
- Added functionality to read JSON file to change title, button color and label based on orientation of device on M5Core2

18/05/24
- Added functionality to receive JSON file over MQTT from PC GUI software to update configuration on M5Core2
- Added functionality to send IR code following button press over MQTT on M5Core2
- Created Arduino code used for testing IR transmitter and receiver to verify operation of PC GUI
- Added functionality to connect to specified WiFi network on M5Core2
- Added functionality to save configuration updates to file on M5Core2
- Added functionality to save configuration through power cycles