# Communication between different edge devices

## Abstract
In this paper we will talk about edge devices. We will learn what an edge device is, where it is used, and how different edge devices communicate between each other. What is Internet of Things(IoT) and what is it used for? We will explore what obstacles can edge devices face while communicating between each other, and what can we do to overcome them.

## Introduction
An edge device is any device that interconnects Local Area Network and Wide Area Network. In other words, edge device serves as an entry (or exit) point to the external network. There are various types of edge devices that have different functions, such as data transmission, routing, monitoring, data storage, etc. Edge devices are still relatively new technology for a basic user, so they are commonly used by business organizations and service providers. The usage of edge devices increased with the development of the Internet of Things.<br>
 **The Internet of Things** (IoT) is a term used to describe the network of interconnected physical devices, called "things". Those physical devices are embedded with sensors which communicate and exchange data with other devices in the network.

![](https://github.com/atrujic/Data-Communications/blob/master/Final%20Project/Documentation/whatis-edge_device_desktop.png)

As we mentioned above, there are various types of edge devices that serve different purpose on the network. The most common edge device is an **edge router**. The purpose of an edge router is to connect a local area network such as a campus network to a wide are network or the Internet. From this example we can see that edge router acts like a bridge between two or more networks. 
<br>
As we discussed, IoT have brought the usage of edge devices to a new level. From the basic consumer's point of view, the most popular term that is a part of IoT, is a "smart home". **Smart home** is a network of devices and appliances which are controlled via a single device such as a smartphone or smart speaker. An example of a Smart Home is having a Smart TV that has Amazon's Alexa integrated with it, and an echo dot. Having an echo dot, you can command Alexa to turn the TV on or off, change the volume, switch channels, etc. More and more smart devices are now Alexa compatible and can be controlled with the voice. 
## Methodology
In the previous sections we defined what an edge device is, and what is its primary purpose. In this section we will see how edge devices are used in the real world, and what are some of their advantages and disadvantages. We said that the edge devices find their use mostly for providing connectivity between distant networks, but here are some other ways in which a user can implement them to get the most out of their features:
<br>
1) Wireless networks - WAPs (Wireless Access Points) provide access to a wired network, therefore, this is a perfect example of an edge device
2) Security features - In WAPs and VPNs there is another example of an edge device's applicability since they provide a layer of security to users connecting through them
3) Dynamic Host Configuration Protocol (DHCP) - they are often integrated and work alongside edge devices such as already mentioned WAPs and VPNs, by establishing connection and giving out a network IP address of the local network to an eternal user
4) DNS services - (Domain Name System) provide services related to DHCP, because they provide the lease of the IP address, to a user connecting to a local network and when the lease expires, the user needs to get a new one
<br>
These are some examples of implementation of edge devices, but their prime is best seen in a relationship between _cloud computing_ and _IoT_. In order to go further with this topic, one must first better understand what are IoT devices.<br>
As the name itself says, they are devices connected to internet, but some devices included here are not like the ones users are used to. Sensors take a big share in working of these not so traditional devices. Sensors can be used to measure temperature, to control lights, or they can be used as scanners (Radio frequency identification- RFID). To be more specific, devices using sensors are not actually edge devices but they are placed in a very close proximity of actual edge devices and they use them as a gateway (they send data through them); that data is then processed and analyzed at the desired end point in the system.
As stated above, business and companies with a large amount of devices connected in the network make the most use of this. Just one example is a company that has a thousand devices connected within a network, and it is somewhat logical that a network congestion can happen, but that is when edge devices come into play. They prevent multiple devices taking the same connectivity channel at the same time by storing and collecting data in a more distributive way, close to the end points. By doing this, they are conserving network resources, prevent congestion and enhance the functionality of the network.
<br>
With the features and use cases stated above, one can conclude that edge devices are essentially bridge devices between two distant networks, but they are also finding their use in cloud connectivity, and this trend will just keep on growing. But, what is common two all edge devices regardless of above mentioned use cases, are two of their essential functions:
<br>
Edge device has to provide physical connections to both networks in play, and it also must allow data trafficking at both end points.
<br>
As stated above, primary advantage of edge devices is that they are providing expanded access to client users to the networks which would otherwise be impossible to access (WAPs providing access to wired networks through edge devices). <br>
Future is bright, but there are some concerns regarding edge device:<br>
1) Device management - Yes, edge devices provide access for numerous devices, but those devices all have to be registered in order to be controlled and managed properly on the network, and best solution is yet to be found.<br>
2) Security - as with everything on the internet today, security is a big task. Luckily, most edge device have integrated some security levels within them (already mentioned above, VPN), but it is important to keep them updated and also compatible with the other security features in the company's system.<br>
3) Bottlenecks - even though they are supposed to spread the data through different channels, they still can get overflown with data if they fail to handle incoming traffic

## Results
This project covered the topic of edge devices. In the introduction part, information about what edge devices are and how are they used was provided. Additionally, the term Internet of things (IoT) was explained and how it is related to this topic. In the methodology, some issues and concerns regarding communication between edge devices were presented and possible solutions provided, as well as the reasons for importance of edge devices in the the upcoming years.

## Future Work
Technology is ever evolving field and as mentioned in methodology, better solutions for security problems and data management are needed in order to maximize the potential of edge devices, and that is what the future work should be focused on.

## References 
https://searchnetworking.techtarget.com/definition/edge-device