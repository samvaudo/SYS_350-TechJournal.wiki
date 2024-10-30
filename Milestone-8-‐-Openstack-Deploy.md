## Deliverable 1:

![Screenshot 2024-10-30 105707](https://github.com/user-attachments/assets/e0719828-3e16-47ec-99d4-a7fee8eeae72)


## Deliverable 2:

![Screenshot 2024-10-30 105849](https://github.com/user-attachments/assets/d707a650-e815-4faf-a882-cf678a7e2f4e)

## Deliverable 3:

### Command to install CRD:

1. Install Deb file from [g.co/crd/headless](g.co/crd/headless)

2. `cd Downloads`

3. `sudo dpkg --install chrome-remote-desktop_current_amd64.deb`

4. `sudo apt install --assume-yes --fix-broken`

5. Copy 'DISPLAY' Command from CRD

6. Enter PIN and sudo password

DONE! 

### How to install OpenStack:

Install an Ubuntu Variant, with a minimal install.

1. `sudo snap install microstack --devmode --beta`

    - Confirmation: `microstack (beta) ussuri from Canonical✓ installed`

2. `sudo microstack init --auto --control`

    - Should take 15-20 min of `Waiting for <IP Address>:<port>`

3. Open [http://10.20.20.1/](http://10.20.20.1/) from xbuntu system

    - `sudo snap get microstack config.credentials.keystone-password` for password, ADMIN as username

4. In Openstack:

    1. Compute > Images > CirrOS OS
    2. Launch an Openstack Instance for the OS with `microstack launch cirros --name test`
    3. Should provide instructions to access via SSH

5. Access via SSH

    -`ssh -i /home/ubuntu/snap/microstack/common/.ssh/id_microstack cirros@<IP>`

7. View Uptime and Instance

    - On CirrOS: `$uptime`
    - On OpenStack, Compute > Instances



