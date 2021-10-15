In this lab, we started to look at variable-length subnet masking (VLSM) which allows for networks to be more efficiently used. We also created the network on Packet Tracer and represented how packets move between the different subnets. 

## Important Vocabulary:

**VLSM:** Variable-Length Subnet Masking, this is to create more efficient networks so that the subnets are related to the actual size of subnet needed. If you need 10 hosts you will use the CIDR with the closest amount of host IDs that is over what is needed. 

**Usable Hosts:** This is how many hosts can be used in a subnet. The first host is always one more than the network start and the last hose is always one less than the broadcast host. 

**CIDR:** This is the number of bits being used to make different subnets. 
Increments: This is the spacing between the subnets, meaning how many IP addresses apart they are. 

## Creating VLSM Tables
To create the table for the lab I used a combination of the VLSM chart and the VLSM calculator in the canvas modules. I used the increments on the chart to determine where the next network would start. I first needed to figure out how many hosts were needed and the CIDR that could accommodate that many hosts. I then used the increment associated with the CIDR on the VLSM chart to know where the next network would start. I determined what order the networks would go where by putting them in descending order based on their host ID numbers. Lastly, I checked my work using the VLSM calculator that was in the module and double-checked my results  

## Putting it in Packet Tracer
In order to put it into Packet Tracer, I needed to make sure that I kept everything organized so I did so by labeling all of the different networks. Then for the end devices, I put two devices each using the first and last host options as the IP addresses. Finally, I tested this by sending a PDU between different hosts on different subnets to make sure that they could all communicate with each other. 

## Reflection
I think that using the calculator alongside the VLSM chart really allowed me to see the pattern myself and why I was doing some of the steps I was. I also think that it was confusing to have the main network router last and I am still not sure if that is quite right but it did need the least amount of subnets. I think the visualization of the network would’ve been more helpful when I was making the chart so I wish I would have done that first because it kind of showed me how the breakup was happening.  The part that I really struggled with was getting the network router to send information across to the different subnets. I kept playing around trying to figure how exactly to make them communicate. I specifically used the simulation tool and watched the packet to see what the issue was to help diagnose the problem. 

Google Version: https://docs.google.com/document/d/1Prn9YIb2XyD2eR1d0cpJ-No6VSigPhIz3tazbwxUkv8/edit?usp=sharing