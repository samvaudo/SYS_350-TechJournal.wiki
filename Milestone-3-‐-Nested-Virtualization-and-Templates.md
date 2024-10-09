# Part 1: Nested Virtualization

## Step 1: DNS Entries on DC

Create DNS and PTR records for nested1 -> nested3 with 10.0.17.20,.30,and .40 respectively.

Deliverable 1:

![d1](https://github.com/user-attachments/assets/e295a843-4030-4b4f-b1bb-ba6db4e344ff)

## Step 2: ESXi Start

With in ESXi (Not vcenter), autostart in this order:

* pfsense
* mgmt1
* AD (DC)
* vCenter

## Step 3: ESXi Virtual Appliances

Install a nested ESXi OVA file and unzip it.

Go to your ESXI host on vcenter > right click > new OVF template > select installed file. Make sure your storage is thin provisioned

For networking, set up nested1 with the same IPs as in step 1. 

Repeat for nested2 and nested3

On ESXi: Networking > Internal > Edit > Security > Override Promiscuous mode and Forged Transmits

Deliverable 2: (nested 3 is simmply being set up)

![d2](https://github.com/user-attachments/assets/11fb2453-907f-48c7-a1e6-2c397e4d3760)

# Part 2: Templates

## Step 1: Configure DHCP

Log into pfsense and enable DHCP server feature

Input Gateway and domain name as normal

## Step 2: New Templating VM

Download Ubuntu ISO

Install a new template VM and install as normal. Set default user/pass combo.

Through vCenter, convert the VM into a template by Shortcuts > VM Customization Specifications

Then, through vCenter, create Ubuntu-01-name using "Clone from template" option. Then, with all other settings on default, set "Customize this VM" and enter the specification when asked. This process of cloning should take a while, but after that, you should have this on the tasks menu:

Deliverable 3:
![Screenshot 2024-10-09 122813](https://github.com/user-attachments/assets/71f98ad5-2f6d-4f39-96d2-9009c2e49695)

Do a similar process with Rocky 8:

Deliverable 4: 
![Screenshot 2024-10-09 150923](https://github.com/user-attachments/assets/374e1a53-2518-4050-bdf7-d7fd30c8cd23)



