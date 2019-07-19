## Configuration

#### Create a network 

By default, the Brainboxe will take the IP address written in it (`192.168.127.254` for me) and the port `9000`. 
1. Connect the Brainboxe to your computer with an Ethernet cable.
1. Configure your computer with a fixed IP address (`192.168.127.253` for example), netmask of `255.255.255.0` and a gateway of `0.0.0.0`
1. wait a minute for the connection to establish (red led turn green)
1. Connect with your web browser to the IP address of the Brainboxe (`192.168.127.254` for me)

#### Must have settings on the Brain Boxes

For the 2 input port :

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

## Connection

On the gray and yellow port :

|  BrainBoxes |  Sick300pro  |
|:-----------:|:------------:|
|  Pin1 (GND) |              |
| Pin2 (RxD-) | Pin23 (TxD-) |
| Pin3 (RxD+) | Pin24 (TxD+) |
| Pin4 (TxD+) | Pin12 (RxD+) |
| Pin5 (TxD-) | Pin11 (RxD-) |

![RS422 connection](doc/RS422.JPG)
![RS422 connection](doc/sick300Connection.JPG)

On the black port :

|  BrainBoxes |     Power supply    |
|:-----------:|:-------------------:|
|  Pin1 (GND) |          GND        |
| Pin2 (+V A) | +5V to +30Volts DC  |

![RS422 connection](doc/power.JPG)

[Brainboxes ES-511-datasheet](http://www.brainboxes.com/files/catalog/product/ES/ES-511/documents/ES-511-datasheet.pdf)

## Run

1. Create a ROS project (don't forget to source the setup.bash)
1. Clone this package in `src`
1. Build with `catkin_make`
1. Run (don't forget to have `roscore` in the background) :
    - If you need to access the RS422 yellow input, you need to add one to the port (9001 by defaut) or 2 if you need to access the grey input (9002 by defaut).
    - To run two time the same package in parralel you need to set a different name to each package with `__name`
    - `rosrun sicks300 sick300_driver _topic_name:=sick2 _port:=9002 __name:=sick300_2`
    - `rosrun sicks300 sick300_driver _topic_name:=sick1`

## Visualise data with rviz
1. Run `rviz`
1. Set `Fixed frame` to `base_link`
1. Add --> By topic --> LaserScan (or the topic name you gave)

## Visualise data in console
To just see messages in console : `rostopic echo laserscan`