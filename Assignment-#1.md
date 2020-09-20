# Local Area Network (LAN)

## Abstract
In this paper we will learn about Local Area Network. What is a Local Area Network, and what is its primary function? We will discuss some of the advantages and disadvantages of a Local Area Network, as well as some issues and limitations. In the end, we will explore and provide possible solutions to those issues.

## Introduction
"A local area network is a communication network that interconnects a variety of data communicating devices within a small geographic area and broadcasts data at high data transfer rates with very low error rates." Typically, devices connected on Local Area Network are located in one physical location, such as a residence, college campus, office buildings, etc. However, LAN can also be connected to other LANs using telephone lines and radio waves. If the devices in LAN are connected using cables, then we say that the LAN is using Ethernet technology. On the other hand, if the devices are connected using radio waves, then we say that the LAN is using Wi-Fi technology.

![Local Area Network](https://github.com/atrujic/Data-Communications/blob/master/Assignment%231/Documentation/LAN.jpg)

Primary function of a Local Area Network is to allow users to share resources within the network. Those resources can include file sharing, printer sharing, video transfers, internet connection, etc. As discussed in the paragraph above, another function of LAN is to interconnect multiple systems. Despite the obvious advantages of LAN, such as the ability to share resources and transfer data securely at high speeds with low error rates, there are still some disadvantages that LAN faces. One of them is that the equipment and support can be costly. Depending on the size of the network, all the cables and devices used to form LAN can cost quite a lot.

![Resource Sharing](https://github.com/atrujic/Data-Communications/blob/master/Assignment%231/Documentation/lan-resource-sharing.jpg)

One of the most common issues that LAN faces is Duplicate IP Addresses. This issue happens when two or more devices attempt to share a single IP address. When this happens, neither of the devices have access to the network. One of the reason why this issue can happen is that 2 computers were assigned the same static IP address. Another reason could be that the Internet Service Provider (ISP) accidentally assigned two people the same IP Address. There are several more reasons why this issue could happen, but in the next section we will see how to resolve those issue and make sure they don't occur anymore.

![Duplicated IP Address](https://github.com/atrujic/Data-Communications/blob/master/Assignment%231/Documentation/duplicated-ip-address.png)

## Methodology
Either two computers were assigned the same static IP address, ISP assigned two people the same IP address, or something else caused the duplicated addresses, there is a solution to this common problem. Depending on the operating system and current network configuration, there are several steps that we can follow to fix the issue. 

Windows - If you have a dynamic IP address:
Step 1: Open Windows Command Prompt (cmd)
Step 2: Type "ipconfig/renew" and press "Enter". This will refresh your dynamic IP address.
Step 3: Check your network connection. Your computer will receive an available IP address that isn’t already taken.

Windows - If you have a static IP address:
Step 1: Open Network and Sharing Center
Step 2: Click Change adapter settings.
Step 3: Right-click on Wi-Fi or Local Area Connection.
Step 4: Click Properties.
Step 5: Select Internet Protocol Version 4 (TCP/IPv4).
Step 6: Click Properties. 
Step 7: Select Use the following IP address.
Step 8: Enter the IP address, Subnet mask, Default gateway, and DNS server.
Step 9: Click OK.

MAC
Step 1: Click on "System Preferences" in your dock. Then, click on "Network".
Step 2: Select "Wi-Fi" on the left side of the window. Then, click "Advanced", which is located on the bottom right.
Step 3: On the next page, select the "TCP/IP" tab and then click "Renew DHCP Lease" on the right side of the window.

To prevent this issue from happening, we can modify our router's configuration to begin assigning DHCP addresses near the top end of our subnet, which will leave the lower addresses available for devices that require static IP addresses.  

## Results
In the previous section we discussed how to resolve issue of duplicated IP addresses in LAN. After following the steps above, the issue of duplicated IP addresses will be resolved, and you will be able to use all the goods that Local Area Network provides. We have successfully resolved the issue, covering both Windows and MAC operating systems. 

## Conclusion
In this paper we learned about Local Area Network, and what is its primary function. We also mentioned its advantages and disadvantages, as well as the most common issue that LAN face, which is duplicated IP addresses. We provided solution to this issue and mentioned what we can do to prevent this issue from happening.

## Future Work
Local Area Network is a wide topic and this paper can be expanded in several different ways. For example, we can discuss in detail how to set up Local Area Network using Modems, Switches, Routers, etc. Another expansion of this paper could be to discuss different topologies that LAN can use to interconnect with different networks. 

## References 
White, Curt. Data Communications and Computer Networks. Course Technology Inc, 2012. 

Services, P., 2020. What Is A LAN? Local Area Network. [online] Cisco. Available at: <[https://www.cisco.com/c/en/us/products/switches/what-is-a-lan-local-area-network.html](https://www.cisco.com/c/en/us/products/switches/what-is-a-lan-local-area-network.html)>.

7 Common Network Issues and How to Resolve Them Fast. www.cbtnuggets.com/blog/technology/networking/7-common-network-issues-and-how-to-resolve-them-fast. 