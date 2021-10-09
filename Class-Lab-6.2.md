For this lab, we created used our knowledge of subnetting to create 5 different subnets and modeled that we could successfully ping between devices. We set the computers to first and last host IDs for each subnet. 

## Important Definitions
**RIP:** Routing Information Protocol, which defines how routers should share information. The importance of it for this lab was purely to let the routers work together and know what the network IP address is. 

**Subnet:** Dividing a network into different sections to improve traffic and organize a network into logical sections. Such as having all of the Skiff computers in one subnet and the Joyce computers in another. 

**Host ID:** This is the ID created by subnetting. The Host ID is the bits being used to differentiate hosts on the network. For instance, if it is a /27 network you will have 5 host bits that can be used to create different IP addresses. Some of the important Host IDs to keep track of are the subnet IDs and the first and last IDs in a subnet section. 

**Classful Subnets:** This is when subnets are created in equal size to one another. For instance, there are 30 hosts in each section of the subnet. 

**PDU:** Protocol Data Unit, a single piece of data that is passed between devices to check connectivity. 

## How to Quickly Ping Devices in Packet Tracer:
If you are looking to quickly ping devices and do not want to go through an end devices GUI you can use the PDU tool which allows you to first select the source device and then the end device. This will also pop up in the PDU window at the bottom and tell you whether the ping was successful or not. The PDU button looks like an envelope and is located next to the drawing tools in the top bar. 

## Troubleshooting Tips
* Make sure all of the ports are turned on.
* Make sure that all of the links are up and if they are not check the ports and ensure that you are using the correct cable.
* Ensure that you have the correct IPv4 and subnet masks on the devices. 
* Check that the clock speeds are the same on the router’s serial ports.
* Check that the default gateways on the end devices are correctly configured.

**Nifty Calculations Spreadsheet made in Lab 6 - 1 and used in this lab as well:**
https://docs.google.com/spreadsheets/d/1oCnu06QAYtZ5KULMvvO6IYHKVXoV31tolTZF5yrq7qI/edit#gid=0

**Link to Google Doc Version:** https://docs.google.com/document/d/1xbGUhNM-r9cvx9grCcp4ujVHb_IAqxuU0wylJtCzXIU/edit?usp=sharing

