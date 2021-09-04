# Class Lab 1-1
This lab involved setting up a Windows 10 VM and practice interpreting commands in the Command Prompt terminal for Windows. 
## Setting up a Windows 10 VM
* To change the Network Adapter type you have to go to the settings on VMware and go under the VM tab and navigate to settings. You will then click on the Network Adapter Device and pick the bridged option. 
* To find the Windows Firewall start by searching for it in the search bar on the dock. Then you will choose the Firewall & network protection option in System settings. You will have to individually click into both the public and private domain settings to turn off the firewall. 
* Domain Join Instead means that you are creating a local account and not connecting it to a Microsoft account. This means that there are no cloud services related to the user account. 
## Important Command Prompts
**ipconfig/all**
* This provides information about the Windows IP configuration and the Ethernet adapter. Some of the important things for this lab as well as to have easy access are Physical Address, IPv4 Address, Subnet Mask, and Default Gateway
* In the cmd line type: ipconfig/all and hit enter

**ping**
* This will send 4 packets to the specified IP address and then you will get a response from the IP address. The response could be “Request timed out.”, “Reply from (IP address sent to) and then it responds with what it received. This is helpful for determining connections. If you get a timed-out response then there is something wrong with the connection. The other helpful bit is the summary at the bottom that tells you how many packets were sent, received, and lost.
* In the cmd line type: ping (Destination IP address or human-friendly name of the website)

**tracert**
* This command will show you all of the different hops that the ping had to go to before reaching the destination IP Address. This is helpful for diagnosing where the problem with a connection is coming from. 
* In the cmd line type: tracert (Destination IP address) 

**nslookup**
* This shows the actual name (IP Address) of the website that you are looking for as well as any of the other IP addresses (IPv4 and IPv6) associated with that website. 
* In the cmd line type: nslookup (Human-friendly name of the website)


[Link to Google Doc Version ](https://docs.google.com/document/d/1OTY8DnIRa2GJtBpI5Irqmg-yASkjf5GzkD7yhfEBN8E/edit?usp=sharing) 

