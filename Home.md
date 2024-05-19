<div style="text-align: justify;">

# Indoor Sound Pollution Mechanical Plant Avatar 
## Project and Scenario Description
The aim of this project is to judge the quality of the environment using three sensor mediums. These mediums are temperature, Co2 content and acoustic sound level. 

The acoustic sound level and temperature dictates whether the flower is open (sound level is low and temperature suitable) or closed (sound level is high or temperature not suitable).
Acoustic sound level will be sensed by a Ky-038 Sound Sensor connected to an analog input on the Thingy52. The GUI will display the current sound level and will be able to control the threshold that affects whether the flower is open or closed. 
Temperature will be sensed by the on the Thingy52 and displayed on the GUI. The threshold will also be controllable by the GUI. 

The vibrancy of light from the petal LEDs will signal The CO2 content within the surrounding air. This will be displayed on the GUI. 

As the Thingy52 has Bluetooth connectivity, the Thingy52 will communicate sensor data with the nRF52 board via iBeacon protocol. The nrf52 board will serialise this data and send it through UART to the PC, where most of the data processing will occur. The PC will process this data using Kalman Filtering and data fusion and the thresholds and publish a message to MQTT, most likely comprising of LED strength and Open or Close status.  As the flower does not has WiFi connectivity, the m5Core2 will receive these MQTT packets and respond with 1 digital signal PWM signal for open(180 degrees) or close(0 degrees) and 1 analog signal corresponding to an LED level, 1-10.

## KPIs

In order to measure the project's success and its ability to meet to the brief, five KPIs were selected as specific goals. Since there are no clearly measurable quantities, the KPIs cover the broad categories that are required for a viable solution, as following:
* Sensor Measurements: Can the Thingy52 record CO2 levels? Temperature? Sound levels via the sound sensor? Are these quantities accurate? Reliable? Stable?
* Measurement Display: Does the PC GUI receive measurements from the Thingy52 (Bluetooth) via the NRF board (UART)? Are these clearly shown on screen with corresponding units? Are they accurate? Do they update in a reasonable timeframe?
* Flower Control: Can the flower petals be adjusted (open/shut)? Is the LED brightness controllable? Can these outputs be driven by the M5Core 2 GPIO pins? Are the levels fine-grained (half open, half dim)?
* Communication: Does the Thingy52-NRF board Bluetooth connection work? Can the PC GUI receive data from the NRF board over UART? Is the mechanical flower controlled by the PC GUI through Wifi? Are these connections all reliable? Are the communication protocols clearly defined?
* Flower Sensitivity: Do the sensor values directly influence the mechanical flower outputs? Can this be demonstrated? Is the response observable? Are the thresholds customisable via the PC GUI? Does the response occur within a reasonable timeframe?

## System Overview
A block diagram was created to outline the workflow and visualise interactions between various subsystems:

![image](https://github.com/Shreya-Personal/Flora-Green/assets/110072385/e7abd24f-c897-450a-b97f-d520cca16724)

## Sensor Integration 
Expanding on the details provided in the block diagram above, various sensors need to be integrated cohesively to create the overall solution.
* Temperature: communicated via Bluetooth, sent to PC via UART, displayed on GUI, control mechanical flower petals via Wifi in combination with sound level, acceptable threshold is customisable via GUI.
* Sound levels: communicated via Bluetooth, sent to PC via UART, displayed on GUI, control mechanical flower petals via Wifi in combination with temperature, acceptable threshold is customisable via GUI.
* CO2 concentration: communicated via Bluetooth, sent to PC via UART, displayed on GUI, control mechanical flower LED brightness via Wifi, acceptable threshold is customisable via GUI.

## Wireless Network Communication
### Network Topology:
Sensors (using Bluetooth beacon) -> Base Node \
Base Node (using MQTT) -> Mechanical Plant Device
### IoT Protocols:
**Bluetooth Beacon:** Used for short-range communication between sensors and the base node. It includes a preamble (0xFF), UUID (0x7353), and data packets containing sound amplitude, temperature, and CO2 levels, followed by an end-of-transmission signal (0x56). \
**MQTT (Message Queuing Telemetry Transport):** Used for communication between the base node and the mechanical plant device. It uses a JSON format message with fields for time, petal status (open or closed), and brightness level (1 to 10). 
### Wireless Protocol Diagram 
<img src="https://raw.githubusercontent.com/Shreya-Personal/Flora-Green/main/Diagrams/WirelessProtocolDiagram2.png" alt="General Device Diagram">

*Figure: Wireless Protocol Diagram* 





### Data Rate 
Bluetooth Data Packet contains 72bits per transmission. Sensor values will be taken per second so this is assumed as 72bits per second. \
The MQTT JSON string includes 33 Characters which is 33 bytes of information in UTF-8 and ASCII encoding. Therefore the data rate is 66 bytes per second. 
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
### Task Assignments 
| Task                               | Difficulty | Assignee | Completion|
|------------------------------------|------------|----------|----------|
| Thingy:52 (Sensors) - Zephyr                               |          |
| - Co2 Sensor Reading               |  E         | SS       |    Y      |
| - Temperature Sensor Reading       |  E         | SS       |    Y     |
| - Sound Sensor Reading               |  H         | SS       |   Y       |
| - Bluetooth Transmission           |  M         | SS       |    Y      |
| nRf52840 (Base Node) - Zephyr                              |          |
| - Bluetooth Receive + Filtering    |  E         | SS       |    Y      |
| - Serialisation of Data            |  M         | SS       |    Y      |
| - UART send to PC                  |  E         | SS       |    Y      |
| PC (Base Node) – Python                                    |          |
| - Read Sensors (UART)              |  E         | SS       |    Y      |
| - GUI Sensor Value Display         |  M         | JW       |     Y     |
| - GUI Sensor Control Slider        |  M         | JW       |     Y     |
| - Data Fusion (TBD)                |  H         | SS       |     Y     |
| - Publish MQTT                     |  E         | SS       |     Y    |
| M5Core2                                                    |          |
| - Subscribe MQTT                   | E          | SS       |    Y      |
| - Send digital + analog signal     | E          | SS       |    Y      |
| Flower – Arduino IDE                                       |          |
| - Petal Servo Control              |  E       | JW       |      Y    |
| - Petal LED Control                |  E       | JW       |      Y    |

### Team Member A: Shreya Singh (SS) 
I am to handle all the communication between the base node and the sensor nodes due to my experience with these controllers. Tasks such as sensor readings, Bluetooth transmission, serializing data, and managing MQTT communication align well with my practical experience of wireless protocols learnt within the course as the lab's partner A. I, therefore, am completing these tasks and detailing all relevant wireless protocol for packeted data. 

### Team Member B: James Walker (JW)
Since I made the GUI for Prac 3, I am going to continue with the PC GUI for this task, requiring some expansion on the previous task. Furthermore, I take responsibility for the flower outputs, using the Wifi connection to directly control the servo motor for the petals (PWM) and the LED brightness (analog) with GPIO pins.

![Untitled](https://github.com/Shreya-Personal/Flora-Green/assets/110072385/1ff16fbc-896c-4ea0-bac8-360a2f96abac)


## Equipment Needed
- nRF52840 Board 
- Thingy52 
- Sound Sensor (KY-03) 
- M5core2 
- Mechanical Flower w/ servo and playground express board


## Achievement of KPIs

This project achieves all of its goals as set out by its proposal and the associated KPIs. The system overview diagram is fully accurate, summarising the end-to-end process for the flower control.
* Sensor Measurements: fully accurate and reliable, Kalman filter stabilises
* Measurement Display: sensor data and flower status is clearly displayed on screen, updates within 1s
* Flower Control: petals open and shut, LEDs have adjustable brightness, M5Core2 is capable of controlling
* Communication: Bluetooth works, UART works, Wifi works, mostly reliable and reconnects as needed
* Flower Sensitivity: flower is controlled by sensor values, demonstrable by changing threshold ranges

![image](https://github.com/Shreya-Personal/Flora-Green/assets/110072385/8cb38461-9fe2-4702-81b4-21597a533a52)

## Project Configurability and Field Deploying Plan
The steps taken to ensure the project can be reconfigured or deployed include: 
- Building the software in a modular fashion, where extra threads can be added to increase functionality. 
- Ensuring correct wiring diagrams so hardware can be replicated. 
- Header files so that shared data structures can be altered. e.g UUID of Bluetooth platform. 
- Clear build instructions within ReadME.md to get started. 

</div>