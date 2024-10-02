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

**Deliverable 1**
![Screenshot 2024-09-11 124004](https://github.com/user-attachments/assets/4c00fbe6-c49d-4a9c-a7e3-e608c20e0214)

**Installing VCenter**

* MGMT1 should have a search domain of name.local
* Nslookup vcenter.name.local should resolve on MGMT
* DNS records need to be established for vCenter and ESXi
* Make sure ESXi is timesynced with ntp.org
* Mount VCSA ISO on MGMT
* Install with thin disk
* Default vcenter domain/admin is administrator@vsphere.local
* Update > stage & Update
* Create a data center on vcenter called SYS350
Deliverable 2:

![Screenshot 2024-10-02 093737](https://github.com/user-attachments/assets/ee9d5694-0ffb-4250-ac8e-7534af3e07a9)
![Screenshot 2024-10-02 094019](https://github.com/user-attachments/assets/38b89a2a-958c-4912-a63f-51b36b725def)
![Screenshot 2024-10-02 094103](https://github.com/user-attachments/assets/eb948a7c-21e3-4713-863b-baa7b912801f)


**SSO Integration**

* Join VCenter to domain (Double check time)
* Add name.local to SSO Provider (Administration > Single Sign On > Configuration), then enter domain creds
* Add name.local admins to VCenter admin group (Watch for dropdowns)

Milestone 3:

![image](https://github.com/user-attachments/assets/4ea05e1f-fbfe-45bc-889f-4fb78fe6d037)

Issues:

The vCenter installation stage 2 has been stalling for 2 weeks at time of completion. The error continued to be a typo in the super IP on the domain controller.