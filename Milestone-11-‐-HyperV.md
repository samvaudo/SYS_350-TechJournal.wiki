# Deliverable 1:

![image](https://github.com/user-attachments/assets/c9e7c44f-5828-4fcb-9997-16da62d6e2a7)

# Deliverable 2:

![image](https://github.com/user-attachments/assets/1600eee6-d8ef-4cf3-91ee-309e016387f5)

# Deliverable 3:

![image](https://github.com/user-attachments/assets/246aa0aa-c2be-4f15-92a7-6c82833d407a)

# Deliverable 4:

## Install Windows Server 2019

- Make or have bootable drive
- Press F11 when booting, install windows as normal
    - Clear all partitions and drives of allocated space, then select install on the largest.
- IP is (192.168.3.226)
- DO NOT ENABLE DHCP

Once installed
- Check IP config in windows
- DNS is 192.168.4.4 / .4.5

## Install & Config HyperV

### To install

Server Manager > Manage > Add Roles and Features > Add HyperV

### Config

- New VSwitch called "HyperV-WAN"
    - Select adapter as the active Ethernet Adapter (probably Eth8, but maybe not)
- New VSwitch called "LAN-INTERNAL"
    - Select "Internal Only"

### Misc Config

- Make the following changes
    - hostname as "superX", where X is your super number
    - RDP enabled
    - Make sure that HyperV-WAN has a set IP, with IPv6 enabled
    - Make sure that LAN-INTERNAL has a DHCP address and IPv6 enabled
    - Set timezone to current timezone
    - Disabled updates in sconfig

_See Deliverable 1 for screenshot_

## Install WAC

- Install Chrome (Explorer doesn't play nice with what we are about to do)
- Install WAC from the following address [https://aka.ms/WACDownload](https://aka.ms/WACDownload)
- Navigate to WAC from either:
    - Windows Start menu with "Windows Admin Center"
    - via URL of https://localhost:443/

## Config WAC

- Open Interface
- Go to Settings > Extensions > Virtual Machines and Switches > Install

_See Deliverable 2 for screenshot_

## Create VM 1

- Create A pfsenseVM
- 2 Interfaces
    - One on WAN
    - One on Internal Network
- Disable Secure Boot

for pfSense: 

- Make sure that WAN has a default gateway! This tripped me up for a while.

## Create VM 2

- Windows 11 VM from [https://developer.microsoft.com/en-us/windows/downloads/virtual-machines/](https://developer.microsoft.com/en-us/windows/downloads/virtual-machines/)
- Requirements to install:
    - Gen 2 VM
    - 2 vCPU
    - Disable Secure Boot
    - Enable TPM
    - 4g RAM
    - Configure with 1 interface on the Internal Network

_See Deliverable 3 for screenshot_


