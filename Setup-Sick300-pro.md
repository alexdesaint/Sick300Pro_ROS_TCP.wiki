## Required
- A computer running on Windows (mine was on a virtual machine)
- The sick "USB driver" + "CDS" from [the official website](https://www.sick.com/ag/en/opto-electronic-protective-devices/safety-laser-scanners/s300-professional/c/g187237)
- The RS 232 to USB cable

## Settings

Download my [example](doc/S300LaserScannerConfigurationProtocol.pdf).

### Network

|  Setting name |      Value     |
|:-------------:|:--------------:|
| Baud rate     | 500 kBaud      |
| Send mode     | Continuous data output |

### Security

|  Setting name |      Value     |
|:-------------:|:--------------:|
| Protective field | Uni I/O 3 (Pin13) |
| Field sets, Protective field | Set the area |

### General

|  Setting name |      Value     |
|:-------------:|:--------------:|
| Restart internal OSSDs | Without restart interlock |