# TRYHACKME-Intro-to-LAN-part-2

# TryHackMe Room: Intro to LAN
Technologies and designs that power private Networks. 

Since the inception of the internet (WWW/World Wide Web), there has been consistent testing, trying and implementation of network designs. In regards to networking when the term topology is used, it used to refence the design and look of the network at hand.

## Bus topology
Bus Topology depends on one single shared connection, this is known as the backbone cable. All the devices on the network are connect to this single line.


<img width="536" height="373" alt="images" src="https://github.com/user-attachments/assets/33988886-3daa-43b4-b229-775307a50383" />



### Advantages:
* **Cost Efficient:** Now of the topologies, the Bus topology is one of the most cost-efficient topologies to set up, it requires minimal networking equipment and cabling to connect devices.
* **Scalable:** Easy to set up and further scaling, adding and removing devices.
* **Device Independence:** Unlike the ring topology, if a device fails, then the whole network fails. This is not the case for Bus topology.
* **No central Hardware:** Unlike Star topology there is no switch or hub required, which further reduces cost in regards to equipment and energy costs.

### Disadvantages:
* **Single point of failure:** If a cable in the backbone was to fail or break, then the entire network fails and devices cannot receive or transmit data. In regards to cyber security and network infrastructure, this further hinders CIA Triad, that of Availability, to access data etc.
* **Performance bottle necks:** When numerous devices are connected, the download and upload speeds can be slowed down, aka bottlenecked. In regards to Cyber Security, this can be a cause for concern if, a threat actor was to use a DDoS (Distributed Denial of Service) attack to cripple a network.
