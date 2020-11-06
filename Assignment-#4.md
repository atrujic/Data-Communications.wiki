# Differences between VPN, NAT and DHCP.

## Abstract
In this paper we will learn about Virtual Private Networks(VPNs), Network Address Translation(NAT) and Dynamic Host Configuration Protocol(DHCP). We will explain what each one of these are, tell the difference between them and point out where they can be used in the real world.

## Introduction
VPN is a technology that has gained on popularity in the past couple of years, with increasing number of people using it on a daily basis. But what is a VPN, and what is it used for? VPN acts as a middle man between your device such as pc, laptop or smartphone, and the Internet. It does so by establishing a secure connection between the two. VPN creates a tunnel between your device and the Internet, and secures that connection by encrypting everything that goes through that tunnel, and then sends that encrypted data to an external server. From that external server, the data will be sent to the Internet. As a result, your public IP address will also be different. Having a different IP address on the Internet have a lot of advantages, such as accessing the content that is not allowed in your country, browsing the internet more securely, and it increases your online privacy.

![VPN](https://github.com/atrujic/Data-Communications/blob/master/Assignment%234/Documentation/vpn.png)

Every device connected to the local area network have a unique IP address. When one or more of those devices connect to the Internet, they are assigned a public IP address which will be visible from the outside of the LAN. Every device in that LAN will have the same public IP address. Network Address Translation is in charge of assigning that public IP address to all of the devices in the private network. The main goal of NAT is to make sure that all devices inside a private network can access the Internet through the public IP address. This is very useful in a big private network, with a hundred or more devices, accessing the Internet. IF there wasn't a single public IP address, every device should be using its own IP address, which is not optimal. As we already know, IPv4 is running out of the IP addresses, with IPv6 slowly taking over.

"DHCP (Dynamic Host Configuration Protocol) is a network management protocol used to dynamically assign an Internet Protocol (IP) address to any device, or node, on a network so they can communicate using IP." As we already discussed, every device in the network has its own unique IP address. DHCP basically automates that process of assigning IP address, so the network administrator doesn't have to manually assign IP address to every device on the network. DHCP makes life of the network administrator a lot easier, as it will basically assign new IP address, even if the devices are moved from one place to the other.

## Methodology
Write about advantages and disadvantages of each.

## Results
Repeat everything.

## Conclusion
Repeat everything again.

## Future Work

## References 
https://vpnoverview.com/vpn-information/what-is-a-vpn/ <br>
https://whatismyipaddress.com/nat <br>
https://searchnetworking.techtarget.com/definition/DHCP