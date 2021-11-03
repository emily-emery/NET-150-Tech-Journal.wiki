In this lab, we investigated what static routing was on a preset network. We used the CLI window in Packet Tracer to set up static routes and then described what we noticed before and after routing using pings. 
## What is a Static Route?
A static route is a path for packets that are manually set. In Packet Tracer, you have the ability to either use commands in the CLI window or you can use the GUI, either way, you will need to provide it with a network, subnet mask, and next hop. 
## Show IP Route Command
This command allows you to see all of the networks that a specific router can see. If you have not done either static or dynamic routing then it will only show the networks directly connected to the router. If you have done some routing it might show an “S” or “R” next to the IP meaning that it is statically routed or RIP routed. 

## Configuring a Static Route
Here is the steps that you would go through using CLI window in Packet tracer:
- Type “enable”
- Type “config terminal”
- Then you will need to figure out what the network path is that you want to set
- Then use this command to set it:
    * ip route [network] [subnet mask] [next hop]
        * Network is the network that you would like to add
        - Subnet mask is the mask of the networking you are adding
        - Next hop is the next place that the packet can go within the known network to get to the wanted address. This is usually the serial port on routers.
- Once you do that for all of the routers you want to configure then you can check that the router can see all the other networks by using the “show ip route” command. You do need to be out of the config terminal though so make sure you exit before running the command. 

Link to Google Docs version: https://docs.google.com/document/d/179RLq2AClIHVoywhjrIQSfWqFwdEsoovLCdmdxcIDBc/edit?usp=sharing