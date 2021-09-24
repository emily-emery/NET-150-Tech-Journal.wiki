In this lab, we looked at MAC Address tables that switches create by using ARP. We looked at what it means for computers to be on the same network. 
# Important Vocabulary and Notes
**ARP:** Address Resolution Protocol, this is the protocol that is used by the switch to get the MAC Address of a device that they do not know so that they can directly send information to that device.
**Switch:** This is a device that works on the Data Link level of the OSI model because it routes information using MAC addresses. There are switches that work on multiple layers of the OSI model called multilevel switches. 
**Port:** This is the physical location that the connection is made. The port address is remembered by the switch and what device that is connected to so that it can directly route information. 

* There are no IP addresses set for any of the ports on the switch or the PCs before connecting them together.
* There was also no ARP entries in PC0
* Even after adding IP addresses to the PCs, there were still no ARP entries when they were not connected.
* The MAC Address table is also empty
* A MAC Address table is set up with columns for VLAN, MAC Address, Type, and Ports.
# Questions based on the lab?

## What does it mean for PCs to be on the same network?
Computers on the same network mean that all of the computers on the network can talk directly to each other but if they want to talk to a device on a different network they will have to go through a router in order to reach the other device. All devices on the same network will also share the same first three octets in the IP Address. 

## What is a MAC address table do?
This is a table kept by the switch to know where to direct information within the network. 

## Example of a MAC address table:
There is also usually a type and VLAN section in the actual table that the switch keeps. These were the values that were important for this lab. 

| MAC Address      |    Port  |
| ---------------  | -------- |
| 0001.978a.6e31   |   Fa0/2  |
| 0030.a3a4.1d64   |   Fa0/1  |
| 0050.0f5d.1c68   |   Fa0/3  |
| 0050.0fb8.1db3   |   Fa0/4  |

Link to Google Docs version: https://docs.google.com/document/d/1S2tEuIsTovY57DWf_cgEV0LT77-LKNKTvJK9Mu5dwYc/edit?usp=sharing