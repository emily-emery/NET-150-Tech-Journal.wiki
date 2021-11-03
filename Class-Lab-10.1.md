In this lab, we configured a network using RIP and the CLI window in Packet Tracer. It allowed us to investigate how RIP works and how it can speed up and simplify connecting networks. 
## What is RIP?
RIP is Routing Information Protocol. This is a protocol that uses a distance-vector model to determine which routes to take. In RIP hop count is a routing metric and is limited to 15 hops between networks. 
## Configuring RIPv2 on Packet Tracer
In the CLI window type these commands:
- enable
- config terminal
- router rip 
- version 2
- network  [the network]
    * The network in brackets are the networks that the router is directly connected to. Once connected to these networks it will be able to share information across all of the networks that are connected. 
- To check your work:
    *Type exit twice to get out of the configuration terminal and then type “show ip route” and this should be all of the networks that are connected. This is where you can check if you are missing any networks that should be there. 
## Helpful Tips:
- You can use simulation mode to see how RIP packets move throughout the network to find the quickest route. 
- You can look at the individual packets in simulation mode under the event list. This can help see what the next hop is for certain IP addresses or what part of the OSI model you are working with. 

Google Doc Version: https://docs.google.com/document/d/1kmnHgEQgboctwjtW2tRuE39m01ZgI_3a_cSRU4o0lq4/edit?usp=sharing