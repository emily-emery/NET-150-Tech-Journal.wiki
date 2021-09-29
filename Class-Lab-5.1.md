In this lab, we looked at what happens when you ping a device on another network. In this instance, it was a computer pinging a computer on another network through a switch and a router. We also looked at what a sniffer does and how it can be helpful when looking at packet data. 

## Connecting to a Router
There are many things to keep in mind when connecting to a router. Here are a couple of things:
* Anything attached to a router through a port is a different network, even if it is only a PC. 
* The ports on Packet Tracer do not default to on, so don’t forget to turn on the ports. 
* Sometimes it is easier to just grab an empty router so that you can put on the specific ports you need in the quantity you need so there is less confusion.
* Turn on port labels so that you can easily tell what port the wire is connected to.
* Using the automatic connection tool allows you to not have to figure out whether the connection should be a copper straight-through or crossover, it makes things far more simple. 

## What is a Sniffer
A sniffer is a device in Packet Tracker that reads traffic in one direction and allows the user to see what time of protocol is being used as well as how the packet is made up of. You have to be mindful of what port you are connecting to because it can only look at the traffic that is incoming. 
## How are Sniffers Helpful 
Sniffers are helpful because they allow you to see the traffic on the network much like when we used Wireshark. It gives the user the type of protocol being used as well as a breakdown of the packet in a visual representation. It also gives helpful information like the source and destination MAC address or IP address depending on what the user is having the computers do. 

## How to Place a Sniffer in Packet Tracer
Placing a sniffer in Packet Tracer is super simple! You put it in between the two devices that you are trying to get incoming traffic from. In this instance, it was placed between a switch ( and later a hub) and the router. The only thing to be really careful about is what ports you are connecting so that you know what incoming traffic you are looking at. 

## The Difference between a Hub and a Switch using a Sniffer
The first thing that I noticed between the Switch and the hub is that there are far few packets on the side panel. The only packet that was different on the hub was the first packet and it was using address resolution protocol to figure out where the following packets were going. The other was ICMP packets that were all being sent to the same port on the router. The switch however has STP packets between the ICMP which makes for more traffic. I assume this is happening because the switch is trying to directly go to the router whereas the hub is just broadcasting the information. 

Link to the Google Doc version: https://docs.google.com/document/d/1BwpqgcfAGSMLlldKhfdSipfaCIqOc08F82Cpm-ahvNo/edit?usp=sharing