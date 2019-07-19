[Setup Brainboxes (RS422 to Ethernet)](https://github.com/alexdesaint/Sick300Pro_ROS_TCP/wiki/Setup-Brainboxes-(RS422-to-Ethernet))

[Setup Safety controller (UE410 MU4T5)](https://github.com/alexdesaint/Sick300Pro_ROS_TCP/wiki/Setup-Safety-controller-(UE410-MU4T5))

[Setup Sick300 pro](https://github.com/alexdesaint/Sick300Pro_ROS_TCP/wiki/Setup-Sick300-pro)


### General connection

![Alt text](doc/shematic.svg)

```dot
digraph G {
    graph [rankdir = LR, splines=lines];
    edge[dir=none]
    node[shape=record];
    V1[label="{ Power Supply |{<vcc> V+(24V)|<gnd> V-(GND)} }"];
    V2[label="{ Power Supply |{<vcc> V+(24V)|<gnd> V-(GND)} }"];
    V3[label="{ Power Supply |{<vcc> V+(24V)|<gnd> V-(GND)} }"];
    V4[label="{ Power Supply |{<vcc> V+(24V)|<gnd> V-(GND)} }"];
    
    S1[label="{ {<p1> 1|<p2> 2| | | }|Sick 300 |{<p23> 23|<p24> 24|<p11> 11|<p12> 12|<p13> 13} }"];
    S2[label="{ {<p1> 1|<p2> 2| | | }|Sick 300 |{<p13> 13|<p23> 23|<p24> 24|<p11> 11|<p12> 12} }"];
    BB[label="{ {<B1> 1|<B2> 2}|BrainBoxe\n Black Port} }"];
    BG[label="{ {<B1> 1|<B2> 2|<B3> 3|<B4> 4|<B5> 5}|BrainBoxe\n Gray Port} }"];
    BY[label="{ {<B1> 1|<B2> 2|<B3> 3|<B4> 4|<B5> 5}|BrainBoxe\n Yellow Port} }"];

    FC[label="{ {<I1>I1|<I2>I2|<I3>I3|<I4>I4}|Flexi Classic\n side 2|{<Q1>Q1|<Q2>Q2|<Q3>Q3|<Q4>Q4}} }"];
    FC2[label="{ {<X1>X1|<S1>S1|<X2>X2|<S2>S2|<S3>S3|<EN>EN|<A1>A1|<A2>A2}|Flexi Classic\n side 1} }"];
    
    R1[label="{ {<85>85|<86>86|<30>30|<87>87} | Relay }"]

    V1:vcc:e -> S1:p1:w;
    V1:gnd:e -> S1:p2:w;
    
    V2:vcc:e -> S2:p1:w;
    V2:gnd:e -> S2:p2:w;
    
    V3:vcc:e -> BB:B1:w;
    V3:gnd:e -> BB:B2:w;
    
    V4:vcc:e -> FC2:A1:w;
    V4:gnd:e -> FC2:A2:w;

    FC2:X1:w -> FC2:S1:w;
    FC2:X2:w -> FC2:S2:w;
    
    V4:vcc:e -> FC2:S3:w;
    V4:vcc:e -> FC2:EN:w;
    
    FC:Q4:e -> R1:85:w;
    GND:e -> R1:86:w;
    Vcc12V:e -> R1:30:w;
    Engine:e -> R1:87:w;
    
    S1:p23:e -> BG:B2:w;
    S1:p24:e -> BG:B3:w;
    S1:p11:e -> BG:B4:w;
    S1:p12:e -> BG:B5:w;
    S1:p13:e -> FC:I1:w;
    S1:p13:e -> FC:I2:w;
    
    S2:p23:e -> BY:B2:w;
    S2:p24:e -> BY:B3:w;
    S2:p11:e -> BY:B4:w;
    S2:p12:e -> BY:B5:w;
    S2:p13:e -> FC:I3:w;
    S2:p13:e -> FC:I4:w;
}
```