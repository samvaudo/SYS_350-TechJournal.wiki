# Milestone 1:

![image](https://github.com/user-attachments/assets/c4ac5a52-196c-4175-94c5-dc2d7ef66768)

# Milestone 2:


# Milestone 3:

# Milestone 4:

# Milestone 5:

## To install Windows Server 19 image on virt-manager:

`sudo apt install qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils virtinst virt-manager`

`sudo virt-manager`

New Instance > Select ISOs > Detect Install as Windows Server 2019 > Customize Config Before Install

Add another CDROM to point to VirtIO drivers

Install Windows! (This should take a while)

![image](https://github.com/user-attachments/assets/d0052391-fb63-4b00-82a7-7336ab59d497)

Set Admin Password to preferred:

![image](https://github.com/user-attachments/assets/1f41b46c-0019-49c7-8011-2534d0dfc86a)

Then `sconfig` and change the following: 

- Time to local time
- OS update (Best practice)
- Update > Manual

Start Powershell and Run the following

- `Enable-NetFirewallRule -name RemoteDesktop-UserMode-In-TCP`
    - Search for "Remote desktop", then `allow remote desktop access to your computer`
    - `Allow remote connections to this computer` then OK
- `Set-ExecutionPolicy Unrestricted`

Install Drivers

Go to your CDROM > `virtio-win-gt-x64` (All default install routine)

Install `virtio-win-guest-tools` as well

Install chrome (Yes IE is dead)

Download and Install CloudBase Init: ([Link](https://cloudbase.it/downloads/CloudbaseInitSetup_Stable_x64.msi))

Image is Ready!

## Import to Openstack

Create a new Openstack Network 

Create the following for the networks:

- A subnet attached to that Network (I used 10.20.30.0/24 with gateway of 10.20.30.1, DHCP for default range)
- New keypair
- Security Group
- Floating IPs

Copy the image from `/var/lib/libvirt/images' to Desktop (Change ownership after, since Openstack needs to access it)

Import the image with the following:

`microstack.openstack image create --disk-format raw --min-disk 0 --min-ram 0 --file ~/Desktop/win2019.img --public winsrv2019`

Create a new flavor

`microstack.openstack --insecure flavor create --ram 4096 --disk 30 --vcpus 2 mediumbigsys350`

Launch a new Instance

`microstack.openstack --insecure server create --flavor mediumbigsys350 --image winsrv2019 --network sys350 --key-name sys350 sys350-server19instance`

Add instance to group

`microstack.openstack --insecure server add security group sys350-server19instance sys350securitygroup`

Associate floating IP

`microstack.openstack --insecure server add floating ip sys350-server19instance <my-floating-ip>`

## Admin Pass Retrieval

`sudo vim /var/snap/microstack/common/etc/horizon/local_settings.d/_05_snap_tweaks.py`

Add `OPENSTACK_ENABLE_PASSWORD_RETRIEVE = True` to the end

Restart UI

`sudo snap restart microstack.horizon-uwsgi`

On the snapshot, a "Retrieve Password" Option should appear


