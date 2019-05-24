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

# Visualise Data
```
catkin_make
rosmake sicks300 sicks300
roscore &
rosrun sicks300 sick300_driver &
rviz &
```
Set `Fixed frame` to `base_link` then
Add --> By topic --> LaserScan

To just see messages in console : `rostopic echo laserscan`