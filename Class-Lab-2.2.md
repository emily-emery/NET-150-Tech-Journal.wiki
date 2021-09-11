In this lab, we looked at what MAC addresses are and how they are used in LAN communication. The other thing that we worked on is learning what Wireshark is and the basic functions and tools that Wireshark offers. 
Important Vocabulary
Default Gateway: The IP address of the networking device that connects to the public network. This allows for the LAN to have private addresses for the connected devices and then have one IP address that communicates outside of the local network. 

**MAC Address: ** The unique address assigned to every network adapter.

**IP Addresses:** Made up of Network ID and Host ID.

**Network ID:** The first part of an IP address that identifies which network you are trying to connect to.

**Host ID: ** The last part of the IP address that tells the network adapter which device you are looking for on that network. 

**Ipconfig:** This tells you a brief summary of the NIC, so the IP address, subnet mask, and default gateway for all the NIC. 

## MAC Address 
A MAC address is unique to every device and is broken up into two parts. The first part (the first 6 characters) is the vendor's ID. Meaning the first 6 characters will tell you who manufactured the device. The last part (the last 6 characters) is the Device ID, this is unique to the device. This allows for differentiation between devices that are from the same manufacturer. 

## How to get a MAC Address
You can get a MAC address from Wireshark or you can also get it from the command prompt terminal. When using the command prompt you can type ipconfig/all and it will show you all of your network adapters and their MAC addresses. You are looking for the line labeled as physical address, which is another term for MAC address. In Wireshark, you would look at the packet, and on the second window where you would find the OSI model breakdown, you can find the source MAC address and the destination MAC address. If you are looking for the MAC address of your own device it will be the source one. 

## What is Wireshark
Wireshark is a tool that monitors and captures data traffic on your device. This allows for you to look at the different packets coming in and out. This is helpful for determining when to increase or throttle bandwidth. It also allows you to know if you are under a DDOS attack by getting overloaded with packets. 

## How to use Wireshark
There is a lot of information that you can gain from using Wireshark so how you use it will depend on what you are looking for. When you start up the program you will need to choose which network adapter you want to capture, you will usually be picking the ethernet connection when using the workstations. Then you will run the different commands that you are wanting to capture. This could be a ping of a website, another device, or a default gateway. This allows you to get information related to the seven OSI steps in one window, all of the packets being sent in the top window, and lastly, the bottom window is the raw data in the packet. If you are looking for a specific protocol you can either filter it in the top bar or you can also just look for the protocol in the protocol column until you find what you are looking for. You can also see things like the source and destination IP addresses of the devices as well. 

## Finding a Protocol in Wireshark
You can either go through all of the packets and look through the “Protocol” column for the specific protocol that you are looking for. You can also use the filter bar at the top to look for a specific protocol, such as in the lab when I was looking specifically for ICMP protocol packets. 

Link to the Google Doc version: https://docs.google.com/document/d/1TMwXeqR-Zwsa-4kSmNJYxzfiC6sqU4tfw5xKHKq7kmM/edit?usp=sharing