# Network congestion

## Abstract
In this paper we will talk about network congestion. We will learn what network congestion is, how does it happen and what can we do to prevent and protect our network from it.

## Introduction
Network congestions is a term that is used to describe the decrease in service quality due to an increase in network load. In other words, network congestion occurs when the amount of the data sent through the network nodes, or routers, exceed their limits. For majority of the Internet users, when they send a request or try do download the data, the network will do its best job to respond to it or deliver the data as quickly as possible. There are no guarantees for the rate at which the data will be downloaded, or that the download will succeed at all. In other words, a file that took you a minute to download today could take several hours to download tomorrow. 

<br>![Network Congestion](https://github.com/atrujic/Data-Communications/blob/master/Assignment%233/Documentation/network-congestion-effects.png)<br>

If you ever said "This website takes ages to load" or "The internet is slow", or something along those lines, that means you experienced network congestion. There are 3 things that can happen when the network is congested: delay, packet loss, and timeouts. Delay, or latency, is the amount of time it takes the data to travel from the sender to the receiver. Packet loss happens when some of the pieces of data(packets) don't reach their final destination. If you ever waited too long for a website to load, and then eventually it failed to load and displayed error like "The request timed out" or "Unable to load the page", then you experienced the timeout. It occurs when the server takes too long to send back the data that client requested, which results in lost connection.

## Methodology
When more packets are sent than what the link can handle, a router can either store the excess packets in a buffer, which will result in a delay, or drop them which will result in a packet loss. The buffer that the excess packets are stored in is essentially a queue which will serve stored packets in First In - First Out manner. Size of the buffer is limited and packet loss can still happen if the buffer is full and new packets keep coming. As a matter of fact, packet loss can happen even when the buffer size is big, so it is the best practice to keep queue size short. 

One solution to fight network congestion on the internet is the usage of TCP Congestion Control algorithm. This algorithm consists of 2 parts: increase algorithm and decrease algorithm. Increase algorithm is responsible for sending packets at the maximum rate until the buffer is full, thus testing the network. When the packet loss occurs, that is the indication that the buffer is full and the network is congested, and the rate at which packets are sent should decrease. Decrease algorithm is responsible for slowing down the rate in order to achieve the optimal loss rates, delays, etc. 

## Results
In the previous section we discussed how to battle network congestion with the usage of TCP Congestion Control algorithm. With the usage of this algorithm, sender keeps sending packets at the higher rates until the buffer is full and packet loss occurs. When that happens, sender realizes that the network is congested and then slows down the rate to keep the network in the optimum condition. 

## Conclusion
In this paper we talked about network congestion. We learned what network congestion is, how does it happen and what can we do to prevent and protect our network from it. As a solution to fight network congestion, we explained the usage of TCP Congestion Control algorithm, explained how it works and how it deals with the network congestion.
## Future Work
Future work for this paper can include explaining other solutions to the problem of network congestion.
## References 
https://en.wikipedia.org/wiki/Network_congestion
https://web.archive.org/web/20140221123729/http://utopia.duth.gr/~emamatas/jie2007.pdf