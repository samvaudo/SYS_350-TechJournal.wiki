To start, import the required ISOs into your storage. Refer to the previous lab on how to do this.

Then, create a new VM with Windows Server 2019 on a new system. Press a key immediately upon boot, and select "Desktop Experience" for the access to the GUI, or non-desktop, which is a headless version, and will need SSH from mgmt1 to manage. We will be doing the Desktop Experience today.

When booting to server 2019, press Ctrl+Shift+F3 to uses sysprep. Run sconfig on powershell when able. Search for all updates if able.

Set updates to manual when done. Set time to EST. Install SSH and now sysprep the system. [Here's the link to a the script.](https://raw.githubusercontent.com/gmcyber/480share/master/ssh-prep.ps1)

Install VMWare tools in ESXi (Actions->GuestOS->Install VMWare Tools). 

Once all is done, set network to Internal, and CD/ROM to internal. Create a snapshot as in earlier labs.

Edit your network adapter to Internal when rebooted. 

**On your AD**
Create an admin user of _"name_adm"_

Create A and PTR Records of:
* Firewall (fw01) 10.0.17.2
* mgmt1 (10.0.17.100)
* SuperX (192.168.3.X)
* vCenter (10.0.17.3)
