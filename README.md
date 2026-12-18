# RFID Production Tracking

**A three-reader RFID prototype for tracking textile items across production stations using an ESP8266 and a web interface.**

Engineering internship at **Zermdini Confection** · Chebba, Tunisia · July–September 2023  
**Mehdi Cheria** · Electromechanical Engineering

The workshop needed a way to record where an item had been scanned and make that information available to the production team. I integrated three RFID readers with one microcontroller and built an enclosure for testing the prototype on the workshop floor.

## How a scan reaches the operator

1. An RC522 reader captures the identifier of an RFID tag presented at a station.
2. The ESP8266 communicates with the three reader modules over SPI.
3. The controller sends scan events over Wi-Fi using WebSocket.
4. The web interface displays the readings for production monitoring.

## Hardware and mechanical integration

| Subsystem | Components and tools | Engineering work |
| --- | --- | --- |
| Identification | Three RC522 RFID readers | Integrated the readers on a shared SPI bus. |
| Embedded communication | ESP8266, Wi-Fi, WebSocket | Connected tag acquisition to the monitoring interface. |
| Electronics | Proteus | Contributed to PCB routing alongside an engineer. |
| Enclosure | SolidWorks, Cura, ABS | Designed a three-part enclosure, prepared it for printing and assembled the prototype. |

## Workshop validation

I tested the three readers together using tagged textile items in the workshop. The trial checked whether readings from each station reached the interface while all three modules were operating.

The next validation steps would be to quantify missed and duplicate reads, test recovery after a Wi-Fi interruption and check how the system handles repeated scans at the same station.

## Repository scope

This page documents the prototype and the work carried out during the internship. The original firmware, web application, PCB files, CAD models and factory records are not included in this documentation release.
