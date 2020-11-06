# Differences between VPN, NAT and DHCP.

## Abstract
In this paper we will learn about Virtual Private Networks(VPNs), Network Address Translation(NAT) and Dynamic Host Configuration Protocol(DHCP). We will explain what each one of these are, tell the difference between them and point out where they can be used in the real world.

## Introduction
VPN is a technology that has gained on popularity in the past couple of years, with increasing number of people using it on a daily basis. But what is a VPN, and what is it used for? VPN acts as a middle man between your device such as pc, laptop or smartphone, and the Internet. It does so by establishing a secure connection between the two. VPN creates a tunnel between your device and the Internet, and secures that connection by encrypting everything that goes through that tunnel, and then sends that encrypted data to an external server. From that external server, the data will be sent to the Internet. As a result, your public IP address will also be different. Having a different IP address on the Internet have a lot of advantages, such as accessing the content that is not allowed in your country, browsing the internet more securely, and it increases your online privacy.

![VPN](https://github.com/atrujic/Data-Communications/blob/master/Assignment%234/Documentation/vpn.png)

Every device connected to the local area network have a unique IP address. When one or more of those devices connect to the Internet, they are assigned a public IP address which will be visible from the outside of the LAN. Every device in that LAN will have the same public IP address. Network Address Translation is in charge of assigning that public IP address to all of the devices in the private network. The main goal of NAT is to make sure that all devices inside a private network can access the Internet through the public IP address. This is very useful in a big private network, with a hundred or more devices, accessing the Internet. IF there wasn't a single public IP address, every device should be using its own IP address, which is not optimal. As we already know, IPv4 is running out of the IP addresses, with IPv6 slowly taking over.

"DHCP (Dynamic Host Configuration Protocol) is a network management protocol used to dynamically assign an Internet Protocol (IP) address to any device, or node, on a network so they can communicate using IP." As we already discussed, every device in the network has its own unique IP address. DHCP basically automates that process of assigning IP address, so the network administrator doesn't have to manually assign IP address to every device on the network. DHCP makes life of the network administrator a lot easier, as it will basically assign new IP address, even if the devices are moved from one place to the other.

## Methodology
Let's discuss advantages and disadvantages of VPN, NAT, and DHCP. As we mentioned above, VPN has a lot of advantages, but there are some disadvantages as well. First, VPN creates a tunnel through which you send the data to the Internet. By creating that tunnel, VPN is encrypting your data so it cannot be deciphered by whoever gets access to those packets. Also, VPN will hide your IP address, which can be both good and bad thing. With different IP address you will be able to access content that might be restricted in your country, but on the other hand, it can slow down your internet connection. Some services, such as Netflix, has blocked the usage of VPN, which means you will not be able to stream your favorite movie on the Netflix if you're using VPN. Most importantly, by using a VPN, your data will be protected and you will have more privacy. However, some VPNs are illegal in some countries, so using it can be risky as you could face criminal charges.

We discussed how NAT makes a network scalability much better by assigning a public IP address to all devices within a private network. However, there are more advantages, and some disadvantages of using NAT as well. We already know that IPv4 addresses are limited and will eventually run out, but by using NAT we are saving some of that space as it will assign one public IP address for multiple devices. On the other hand, NAT makes it harder for network administrator to access and troubleshoot the network remotely. This happens because by assigning a single IP address that is seen from the outside, it is impossible to trace the IP address of the device with a specific IP address.

Lastly, we discussed how DHCP makes life of a network administrator a lot easier by dynamically assigning a unique IP address to every device in the network. DHCP makes configuration of larger network a lot easier, which means that if some changes are made within the DNS, devices in that network will be reconfigured automatically, without administrator having to do the work manually. Unfortunately, there are some issues that can happen with DHCP as well. For example, if your network is using only one DHCP and it fails for any reason, your network will stop working and clients will not be able to make new requests.

## Results
We have discussed some of the advantages and disadvantages of VPN, NAT, and DHCP. We saw how each of them is used and how their usage can be beneficial for us.

## Conclusion
In this paper we learned about Virtual Private Networks(VPNs), Network Address Translation(NAT) and Dynamic Host Configuration Protocol(DHCP). We explained what each one of these are, tell the difference between them and point out where they can be used in the real world.

## Future Work
Future work can include talking more in depth about each term and going more into details.

## References 
https://vpnoverview.com/vpn-information/what-is-a-vpn/ <br>
https://whatismyipaddress.com/nat <br>
https://searchnetworking.techtarget.com/definition/DHCP