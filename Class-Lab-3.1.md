In this lab, we watched the ARP request and responses on Wireshark and we also analyzed the information that can be gained from the ARP requests on Wireshark. 
## Vocabulary
**arp -a:** This gives you the ARP cache which is a list of IP addresses that allows the computer to find the MAC address for a given IP address.

**arp -d:** This will delete your ARP cache and you will have to build it up again. 

**ARP:** Address Resolution Protocol. This protocol is used when the MAC address of the destination device is unknown. A broadcast will be made to all of the devices on the network asking who has the IP address of the device we are trying to connect with. Once the destination device gets the broadcast it will respond with its MAC address. 

## Important Notes:
* You will only be able to see/ping those who are on the same network and because we are using VMs it does not see the neighbor’s computer. 
* Deleting the ARP cache gets rid of the MAC addresses that your switch has kept to know what computer is associated with what IP address.
* If you delete the ARP cache you will have to build it up again and the switch will send out ARP requests anytime there needs to be a connection between two devices. 
* You can use arp-a to see what is in your ARP cache if you are curious about what it is storing or what you might be getting rid of with the delete. 
* By storing the MAC addresses in a table the switch does not have to keep flooding the network with ARP requests looking for the right computer. 
* If you are trying to get an ARP request for a device that your network already knows about you will have to first delete the cache to catch it on Wireshark. 

## Linux and ARP Cache
In Linux, you can look at the ARP cache using arp -n. Then you can use arp -d IP Address to get rid of the table entry for that specific IP Address. Finally, if you want to clear all of the arp caches on Linux you will need to run ip -s -s neigh flush all which will get rid of all the entries similar to Windows when you run arp -d. 

Google Doc Version: https://docs.google.com/document/d/1cN9hoi5zorqkBJG1oWNUKV1HwQpPFMJ-d_1U-iAl-LA/edit?usp=sharing