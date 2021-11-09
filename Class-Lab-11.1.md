In this lab, we configured  VLANs for different floors of a building so that the different departments can share resources but the other departments cannot see the others. 

## Creating VLANs on a Switch
Creating VLANs on a switch is pretty easy. You will need to go to the VLAN database to add to the database the VLANs you would like to create. You will need a number and name for the VLANs and it can be whatever makes the most sense in that situation such as, 10 and Marketing.  Then you will have to configure each port on the VLANs that the particular port you are working on should be able to see. This is a simple checkbox drop-down menu found on the configuring page of each port. 

## Configuring an Interface as an Access Port or Trunk Port
Configuring an Interface an Access port or a Trunk port are done in the same location. There is a drop-down menu on the port configuration page. If you choose Access port it is a one-to-one, so that one port can see one VLAN. On the other hand, a Trunk port can see all of the VLANs that you check off. You will see a drop-down menu for VLANS in the configuration window and then you will check off the one port if you are working with an Access port or multiple if you are working with a Trunk port. 

Link to Google Doc Version: https://docs.google.com/document/d/1yQCcna3CNFqoKj5PDFSYvXcqbwWRvn0C56jwNFebVcQ/edit?usp=sharing