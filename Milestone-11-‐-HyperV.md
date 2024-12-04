# Deliverable 1:

# Deliverable 2:

# Deliverable 3:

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
    - via URL of https://localhost:6516/




