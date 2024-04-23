
# Indoor Sound Pollution Mechanical Plant Avatar 
## Project and Scenario Description
The aim of this project is to judge the quality of the environment using three sensor mediums. These mediums are temperature, Co2 content and acoustic sound level. 

The acoustic sound level and temperature dictates whether the flower is open (sound level is low and temperature suitable) or closed (sound level is high or temperature not suitable).
Acoustic sound level will be sensed by the onboard digital PCM signal on the Thingy52. The GUI will display the current sound level and will be able to control the threshold that affects whether the flower is open or closed. 
Temperature will be sensed by the on the Thingy52 and displayed on the GUI. The threshold will also be controllable by the GUI. 

The vibrancy of light from the petal LEDs will signal The CO2 content within the surrounding air. This will be displayed on the GUI. 

As the Thingy52 has Bluetooth connectivity, the Thingy52 will communicate sensor data with the nRF52 board via iBeacon protocol. The nrf52 board will serialise this data and send it through UART to the PC, where most of the data processing will occur. The PC will process this data and the thresholds and publish a message to MQTT, most likely comprising of LED strength and Open or Close status.  As the flower has WiFi connectivity, it will recieve these MQTT packets and respond accordingly.

## KPIs
## System Overview
## Sensor Integration 
## Wireless Network Communication
## Algorithm Schemes 
## DIKW Pyramid Abstraction 
Below are two DIKW Pyramid Abstractions. The first shows the process of information for the general device. The second poses the situation of evaluating whether an area is suitable for study. 
<table>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Shreya-Personal/Flora-Green/main/Diagrams/General%20Device.png" alt="General Device" style="width: 100%;"></td>
    <td><img src="https://raw.githubusercontent.com/Shreya-Personal/Flora-Green/main/Diagrams/Situation.png" alt="Situation" style="width: 100%;"></td>
  </tr>
</table>


## Team Members and Roles 
## Equipment Needed
## Progress 

