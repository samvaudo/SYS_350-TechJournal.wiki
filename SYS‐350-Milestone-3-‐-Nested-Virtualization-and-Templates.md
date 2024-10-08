# Step 1: Nested Virtualization

Create DNS and PTR records for nested1 -> nested3 with 10.0.17.20,.30,and .40 respectively.

Deliverable 1:

![d1](https://github.com/user-attachments/assets/e295a843-4030-4b4f-b1bb-ba6db4e344ff)

# Step 2: ESXi Start

With in ESXi (Not vcenter), autostart in this order:

* pfsense
* mgmt1
* AD (DC)
* vCenter

# Step 3: ESXi Virtual Appliances

Install a nested ESXi OVA file and unzip it.

Go to your ESXI host on vcenter > right click > new OVF template > select installed file. Make sure your storage is thin provisioned

For networking, set up nested1 with the same IPs as in step 1. 

Repeat for nested2 and nested3



