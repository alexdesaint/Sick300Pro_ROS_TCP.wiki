## Configuration

On Windows, install the "USB driver" + "CDS" from [the official website](https://www.sick.com/ag/en/opto-electronic-protective-devices/safety-laser-scanners/s300-professional/c/g187237) and configure your Sick 300 pro. You can download my config settings [here](doc/S300LaserScannerConfigurationProtocol.pdf).

#### Must have settings on the S300 pro
|  Setting name |      Value     |
|:-------------:|:--------------:|
| Baud rate     | 500 kBaud      |
| Send mode     | Continuous data output |

#### Must have settings on the Brain Boxes

|  Setting name |      Value     |
|:-------------:|:--------------:|
| Port Type     | RS422      |
| Baud rate     | 500 000 bps      |
| Data Bits     | 8 bits      |
| Stop Bits     | 1 bit      |
| Parity        | none      |
| Flow Control  | none      |
| Duplex Mode   | RS422 full duplex |
| Protocol Type | Raw TCP      |

Don't forget to setup the network.

## Connection

|  BrainBoxes |      Sick300pro     |
|:-----------:|:-------------------:|
|  Pin1 (GND) |          NaN        |
| Pin2 (RxD-) |  Pin23 (TxD-) Brown |
| Pin3 (RxD+) | Pin24 (TxD+) Bwhite |
| Pin4 (TxD+) | Pin12 (RxD+) Gwhite |
| Pin5 (TxD-) | Pin11 (RxD-) Green  |

![RS422 connection](doc/RS422.JPG)
![RS422 connection](doc/sick300Connection.JPG)


|  BrainBoxes |     Power supply    |
|:-----------:|:-------------------:|
|  Pin1 (GND) |          GND        |
| Pin2 (+V A) | +5V to +30Volts DC  |

![RS422 connection](doc/power.JPG)

[Brainboxes ES-511-datasheet](http://www.brainboxes.com/files/catalog/product/ES/ES-511/documents/ES-511-datasheet.pdf)

# Networking
By default, the Brainboxe will take the IP address written in it (192.168.127.254 for me) and the port 9000. If you need to access the RS422 yellow input, you need to add one to the port (9001) or 2 if you need to access the grey input (9002).

## Run

1. Create a ROS project
1. Clone this package in `src`
1. Build with :
    ```
    catkin_make
    rosmake sicks300 sicks300
    ```
1. Run (don't forget to have `roscore` in the background) `rosrun sicks300 sick300_driver`

## Visualise data with rviz
1. Run `rviz`
1. Set `Fixed frame` to `base_link` then
1. Add --> By topic --> LaserScan

## Visualise data in console
To just see messages in console : `rostopic echo laserscan`