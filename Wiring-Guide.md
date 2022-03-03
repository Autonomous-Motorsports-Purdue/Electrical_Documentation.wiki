Wiring Guide
====================

Signals grouped by physical connectors

### Key Switch Connector (KS CONN)
connector type: [2 pin](https://www.digikey.com/en/products/detail/amphenol-sine-systems-corp/ATM2PS-CKIT/4415026)
| CONN pin # | description             | MC pin number    |
| ---------- | ----------------------- | ---------------- |
| 1          | to 48V through 15A fuse | n/a (term block) |
| 2          | key switch to MC        | 1                |
___

### Contactor Connector (Contact CONN)
connector type: [2 pin](https://www.digikey.com/en/products/detail/amphenol-sine-systems-corp/ATM2PS-CKIT/4415026)
| CONN pin # | description         | MC pin number |
| ---------- | ------------------- | ------------- |
| 1          | output supply (48V) | 4             |
| 2          | contactor           | 3             |

___

### PCB Connector (PCB CONN)
connector type: [12 pin](https://www.digikey.com/en/products/detail/amphenol-sine-systems-corp/ATM12PS-CKIT/4415031)
| CONN pin # | description | MC pin number    |
| ---------- | ----------- | ---------------- |
| 3          | FWD         | 18               |
| 10         | FS1         | 19               |
| 11         | Throttle    | 22               |
| 8          | REV         | 30               |
| 12         | GND         | n/a (term block) |

### PCB Connector (PCB CONN) (New 2022-03-01)
connector type: [4 pin]()
| CONN pin # | description | MC pin number    |
| ---------- | ----------- | ---------------- |
| 3          | FWD         | 18               |
| 10         | FS1         | 19               |
| 11         | Throttle    | 22               |
| 8          | REV         | 30               |

### Motor Connector (Motor CONN)
connector type: [8 pin](https://github.com/Autonomous-Motorsports-Purdue/Electrical_Documentation/blob/master/Datasheets/Motor/ME1117drawing_MOTOR.pdf)


| CONN pin # | description            | MC pin number    |
| ---------- | ---------------------- | ---------------- |
| a          | sin                    | 21               |
| b          | cos                    | 35               |
| c          | motor power supply (-) | n/a (term block) |
| e          | encoder power supply   | 26               |
| f          | f shorted with g       | n/a              |
| g          | g shorted with f       | n/a              |
| h          | thermistor             | 33               |

### Sevcon Motor Controller Connector (Sevcon CONN)
conntector type: 35 pin
| CONN pin # | signal                   | Terminating Connector |
| ---------- | ------------------------ | --------------------- |
| 1          | Key Switch               | KS CONN               |
| 3          | Contactor out1           | Contact CONN          |
| 4          | Output Supply            | Contact CONN          |
| 15         | Encoder Power Supply (-) | fused wire to GND     |
| 18         | FWD                      | PCB CONN              |
| 19         | FS1                      | PCB CONN              |
| 21         | Sin input                | Motor CONN            |
| 22         | throttle                 | PCB CONN              |
| 26         | Encoder Power Supply (+) | Motor CONN            |
| 30         | REV                      | PCB CONN              |
| 33         | Thermistor               | Motor CONN            |
| 35         | Cos Input                | Motor CONN            |
