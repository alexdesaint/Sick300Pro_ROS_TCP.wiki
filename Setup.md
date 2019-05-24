## Connection

|  BrainBoxes |      Sick300pro     |
|:-----------:|:-------------------:|
|  Pin1 (GND) |          NaN        |
| Pin2 (RxD-) |  Pin23 (TxD-) Brown |
| Pin3 (RxD+) | Pin24 (TxD+) Bwhite |
| Pin4 (TxD+) | Pin12 (RxD+) Gwhite |
| Pin5 (TxD-) | Pin11 (RxD-) Green  |

![RS422 connection](doc/RS422.JPG)
![RS422 connection](doc/power.JPG)
![RS422 connection](doc/sick300Connection.JPG)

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