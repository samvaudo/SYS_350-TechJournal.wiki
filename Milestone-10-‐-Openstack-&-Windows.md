## To install Windows Server 19 image on virt-manager:

`sudo apt install qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils virtinst virt-manager`

# Milestone 1:

![image](https://github.com/user-attachments/assets/c4ac5a52-196c-4175-94c5-dc2d7ef66768)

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

![image](https://github.com/user-attachments/assets/b7e42a7c-4b3e-4a98-b2be-76f86112846f)

Start Powershell and Run the following

- `Enable-NetFirewallRule -name RemoteDesktop-UserMode-In-TCP`
    - Search for "Remote desktop", then `allow remote desktop access to your computer`
    - `Allow remote connections to this computer` then OK
- `Set-ExecutionPolicy Unrestricted`

![image](https://github.com/user-attachments/assets/2dcdf3cc-3212-40db-803a-1977fa7289ec)

Install Drivers

Go to your CDROM > `virtio-win-gt-x64` (All default install routine)

![image](https://github.com/user-attachments/assets/695febda-41e1-44fc-9918-4f2507037c43)

Install `virtio-win-guest-tools` as well

![image](https://github.com/user-attachments/assets/a51dac90-eb37-40ea-8470-d572d5684076)


Install chrome (Yes IE is dead)

Download and Install CloudBase Init: ([Link](https://cloudbase.it/downloads/CloudbaseInitSetup_Stable_x64.msi))

![image](https://github.com/user-attachments/assets/9199664b-45af-4722-a62e-c14775f5e0dd)

When the installation is finished, select both run Sysprep and Shutdown when Sysprep terminates

Image is Ready!

## Import to Openstack

Create a new Openstack Network 

![image](https://github.com/user-attachments/assets/45967529-2553-4776-bb3e-30985e1f5bf4)

Create the following for the networks:

- A subnet attached to that Network (I used 10.20.30.0/24 with gateway of 10.20.30.1, DHCP for default range)
![image](https://github.com/user-attachments/assets/b2164ccc-864b-4ffb-9047-b9afa4feb11c)

- Interface

![image](https://github.com/user-attachments/assets/ad64e752-42c7-40e5-87b3-5234117a0e61)

- New keypair

![image](https://github.com/user-attachments/assets/c13793a9-cda0-4378-b913-7c84cae511da)

- Security Group

![image](https://github.com/user-attachments/assets/e7ea5621-5887-4776-8df6-a16c808cfb11)

![image](https://github.com/user-attachments/assets/3fcf3776-c333-4f3c-933f-c0300b292f1c)

- Floating IPs (`microstack.openstack --insecure floating ip create external`)

![image](https://github.com/user-attachments/assets/248154d5-919b-42de-b5f1-9f7b0746073f)

Copy the image from `/var/lib/libvirt/images' to Desktop (Change ownership after, since Openstack needs to access it)

![image](https://github.com/user-attachments/assets/8c3214d3-24a4-46e5-9dfd-904158d12a87)

Import the image with the following:

`microstack.openstack image create --disk-format raw --min-disk 0 --min-ram 0 --file ~/Desktop/win2k19.qcow2 --public winsrv2019`

![image](https://github.com/user-attachments/assets/684cb484-5fa9-4f47-83e8-a2ac5ad8f0ac)

Create a new flavor

`microstack.openstack --insecure flavor create --ram 4096 --disk 30 --vcpus 2 mediumbigsys350`

![image](https://github.com/user-attachments/assets/031b1cca-db2c-4163-9e3e-640e15258daa)

Launch a new Instance 

`microstack.openstack --insecure server create --flavor mediumbigsys350 --image winsrv2019 --network sys350 --key-name sys350 sys350-server19instance`

![image](https://github.com/user-attachments/assets/2e441d7b-aa06-406b-b1f3-c6d16962a87c)

Add instance to group

`microstack.openstack --insecure server add security group sys350-server19instance sys350securitygroup`

Associate floating IP

`microstack.openstack --insecure server add floating ip sys350-server19instance <my-floating-ip>`

After that, go to GUI and check that the instances isn't in the state "spawning"

## Admin Pass Retrieval

`sudo vi /var/snap/microstack/common/etc/horizon/local_settings.d/_05_snap_tweaks.py`

Add `OPENSTACK_ENABLE_PASSWORD_RETRIEVE = True` to the end

Restart UI

`sudo snap restart microstack.horizon-uwsgi`

On the snapshot, a "Retrieve Password" Option should appear

![image](https://github.com/user-attachments/assets/86da6870-1f11-447a-898b-01a096a21f30)

# Milestone 2:

![image](https://github.com/user-attachments/assets/ed4d5083-bdd0-461f-a882-cc9af6e2cc2a)

# Milestone 3:



# Milestone 4:

