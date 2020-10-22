# How data travel from a computer in network 1 to a computer in network 2 in aspects of LAN, WAN, MAN, HAN and PAN.

## Abstract
In this paper we will learn about technical aspects of how data travel within various networks such as LAN, WAN, MAN, HAN and PAN. We will learn about each of the above mentioned networks, and take a closer look on how data is transferred from one computer to another within the network. In the end, we will discuss what are some issues that we can face while transferring data through the networks, specifically WAN, and what can we do to resolve those issues?

## Introduction
LAN or Local Area Network is a network of interconnected devices that are located in the same home, building, college campus, etc. Typically, LAN is considered to be fast as it can send data at high rates with almost no errors. Local Area Network can be established using cables, in which case it's using Ethernet technology, or using radio waves, in which case it's using Wi-Fi technology. Regardless of the way LAN is set up, its primary function is the same, which is to share resources with other users within the network. Those resources can include file sharing, printer sharing, video transfers, internet connection, etc. We mentioned that LAN is considered to be fast and can send data through the network with very low error rates, so let's discuss how data travels through the network.

There are 2 main models that describe the process of how data travels from one point in the network to the other, and those are TCP/IP and OSI model. TCP/IP is the Internet Protocol Suite and it describes how data should be sent and received in the network. It has 5 layers, Application layer, Transport layer, Network layer, Network Access layer and Physical layer. The data needs to successfully go through all 5 layers in order to reach its destination. Application layer consists of protocols that are used by applications which enables them to exchange data in the network. Examples of those protocols are Hypertext Transfer Protocol(HTTP), the File Transfer Protocol(FTP). Transport layer establishes the connection between the two clients and makes sure that data transfer is possible. This layer can inform the network about any errors that occur, and can provide flow and congestion control. Network layer, often called Internet or Internetwork layer, is responsible for creating, maintaining and ending network connections and is the layer where data transfer actually happens. Process of data transfer from the source network to the destination network is called routing and it will ensure that the fastest path in the network is selected to transfer the data. Network Access layer is responsible for transforming the data into multiple pieces. More specifically, it splits the data into a frame with header, control and address information and error detection code. Not only it splits the data, this layer is also responsible for transmitting these pieces between the clients and the network itself. Physical layer is the last layer in TCP/IP model and its job is to transmit the actual bits over a communication channel, whether it is cable or radio waves. This is the lowest level layer and it includes voltage levels, media choice, etc. 

<br>![TCP/IP Model](https://github.com/atrujic/Data-Communications/blob/master/Assignment%232/Documentation/tcp-ip.png)<br>

Now that we explain how data is transferred in Local Area Network, let's talk about Wide Area Network(WAN). WAN is a network that interconnects devices over the large geographical area such as cities, countries, continents and even the solar system. WAN relies on a MESH topology where each computer, often referred to as node, is interconnected with other nodes and the communication between the nodes is made possible by sub-network. Sub-network makes connection between nodes and the network. There are two types of mesh topology, full mesh and partially-connected mesh. In a full mesh topology, all nodes in the network are connected to each other, while in partially-connected mesh at least 2 nodes are connected to multiple other nodes in the network. Some advantages of a mesh technology is that it can handle a lot of traffic as more than one device can send data at the same time. Because nodes in the network are interconnected, a failure of one device doesn't cause the network to break. On top of that, this type of network is easily scalable as adding new devices will not cause any harm in the network.

<br>![Full-Mesh Topology](https://github.com/atrujic/Data-Communications/blob/master/Assignment%232/Documentation/full-mesh-topology.jpg)<br>

Metropolitan Area Network(MAN) is a network that connects multiple LANs and is usually the size of a city. We can say that MAN is a mix of LAN and MAN as it can connect multiple LANs into WAN. Metropolitan Area Network heavily relies on on fiber optic systems which assures high data transfer rates. Other than fiber optics, MAN can also be set up using leased lines, and high performance routers. Both of those alternatives are good, but fiber optics is still the fastest and that's why it's used the most. MANs are connected with a ring topology. More specifically, majority of MANs are SONET network that consists of multiple rings which makes sure that network can recover as quickly as possible in case of a failure.

Personal are network has the range of only few meters and is used for connecting modern devices such as smartphones, PSs, laptops, TVs in order to enable data transmission between them. Data is transferred via USB or FireWire. Wireless PAN is also very popular since, the users don’t want unnecessary cables in small spaces and this is possible with the use of Bluetooth, Wireless USB, ZigBee…
PANs are most often used to connect devices used for entertainment such as headphones, gaming consoles etc, but they can be connected to other, larger networks as well. That process is called uplink.

Personal Area Network(PAN) is the network that connects wireless devices such as smartphones, laptops, smart TVs, etc. and it covers the area of few meters.


## Methodology


## Results


## Conclusion


## Future Work
 

## References 
 