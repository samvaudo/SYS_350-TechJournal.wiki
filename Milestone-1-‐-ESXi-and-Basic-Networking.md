Deliverable 1: 
Once ESXi is set up through a thumb drive the directory screen should show:
![Screenshot 2024-09-04 100828](https://github.com/user-attachments/assets/1432f750-c34d-42cd-b454-4fc238acfa48)

Once in this screen, navigate to the Storage tab, and attempt to create another datastore. If another device is unavailable, that is OK, simply rename datastore1 to the preferred name.
![Screenshot 2024-09-04 101532](https://github.com/user-attachments/assets/26227f03-a30b-4978-b903-1b6fc74fd034)

Then, upload the desired isos for your VMs in your systems
![Screenshot 2024-09-04 101636](https://github.com/user-attachments/assets/50e93365-1a16-42fe-8fc3-85251e31832a)

After that, enter Networking > Virtual Switches, and create a new virtual switch
![Screenshot 2024-09-04 102104](https://github.com/user-attachments/assets/c301ddff-5dd0-4575-8a86-978305c3dfc4)

Then go back to Port groups, then create a new port group with the new virtual switch.
![Screenshot 2024-09-04 101952](https://github.com/user-attachments/assets/0310151b-6497-4ac5-8d2d-e6478216134e)

Deliverable 4:
To install a VM, go to Virtual Machines, and Create/Register a VM

Pick an ESXi Version, OS platform, and OS Group to install.

Set up VMs as if they were on a physical device.

With a pfsense and mgmt1 setup, it should have a result of this:
![Screenshot 2024-09-04 114956](https://github.com/user-attachments/assets/1d5b8da0-b32f-4703-ba03-de21d88f9129)

Deliverable 5:
Throughout this process, I encountered errors such as:
1. a RAM error with my superbox, requiring me to switch
2. A long wait time between VM installations



In the future: ASK others about issues, they resolve faster if asking questions

