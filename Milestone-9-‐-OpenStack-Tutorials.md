Based on [https://ubuntu.com/openstack/tutorials](https://ubuntu.com/openstack/tutorials)

# Tutorial 3: Services 

## List OpenStack Services

` microstack.openstack catalog list`

![Screenshot 2024-11-06 090935](https://github.com/user-attachments/assets/c7ae9f44-cbf3-4101-888b-c6258e96e0df)

## Keystone Service

`microstack.openstack user list`

![Screenshot 2024-11-06 090956](https://github.com/user-attachments/assets/b394d3ee-9275-4669-95e3-3e66a4148120)

## Glance Service

`microstack.openstack image list`

![Screenshot 2024-11-06 091014](https://github.com/user-attachments/assets/ab0c4827-35a7-4186-8d33-eedb4a10a6f6)

## Neutron Service

`microstack.openstack network list`

![Screenshot 2024-11-06 091049](https://github.com/user-attachments/assets/84e555aa-7046-4354-8198-f9cae2066c79)

## Nova Service

`microstack.openstack hypervisor list`

![Screenshot 2024-11-06 091119](https://github.com/user-attachments/assets/df3e5bd3-22ef-4d34-8c82-c9d4e3659edc)

# Tutorial 4: Dashboard

## Edit the Theme

Admin in top right > Theme > Default or Ubuntu

![ss](https://github.com/user-attachments/assets/493e7b3b-b685-4a72-801d-0f9eadd41863)

## Make a new admin account

Identity > Create User 

Enter the following:
- Username
- Password 
- Primary Project (intended project)
- Role (admin)

![1](https://github.com/user-attachments/assets/f7ae26a8-f2c3-4e29-8f03-c5229347788f)

![2](https://github.com/user-attachments/assets/83bc7a56-459f-4fe8-b819-ef0ee557b169)

## Navigate Project Menu

On the top left > Admin > click the correct project (It is just one at this point, but multiple may show)

![ss1](https://github.com/user-attachments/assets/1c687f7e-9069-4bf4-830a-028d04a038c3)

Project tab has 3 options:

- API access: API endpoints for the project
- Compute: Storage and resources usage for the project
- Networks: Shows all network systems on the project

![ss2](https://github.com/user-attachments/assets/9758f5d0-124d-4e2e-9fa9-c9d4dc5f89a7)

## Navigate Admin Menu

There's 4 tabs to the Admin Menu:

- Overview: displays usage metrics across all projects.
- Compute: provides access to global compute resources, such as hypervisors.
- Network: provides access to global network resources, such as RBAC policies.
- System: provides access to various system information.

![ss](https://github.com/user-attachments/assets/612e25b5-9c8f-43ad-932e-e7f329b56e01)

## Identity Menu

- Domains: provides access to domains.
- Projects: provides access to project accounts.
- Users: provides access to user accounts.
- Groups: provides access to user groups.
- Roles: provides access to user roles.
- Application Credentials: provides access to application credentials.

![Screenshot 2024-11-06 093300](https://github.com/user-attachments/assets/dd05747e-0e6a-4db8-8605-fba1dcc09b64)

# Tutorial 5: Templates

## Manage images

### Via CMD (Glance)

`microstack.openstack image create --disk-format qcow2 --min-disk 8 --min-ram 512 --file ~/Downloads/focal-server-cloudimg-amd64-disk-kvm.img --private ubuntu focal`

Then, run the following command:

`microstack.openstack image list`

![1](https://github.com/user-attachments/assets/0e1186aa-52bd-4e1d-950f-958795c27177)

### Through dashboard

Admin > Compute > Images > Create Image

![Screenshot 2024-11-06 095050](https://github.com/user-attachments/assets/ac524d5b-639e-45bd-b1d6-dc3b72536c3a)

## Manage flavors

### Via CMD

`microstack.openstack flavor create --ram 1024 --disk 10 --vcpus 1 myflavor`

![ss1](https://github.com/user-attachments/assets/7fd392ec-78dd-43f2-8a93-8742d9897cb7)

Then view flavors

`microstack.openstack flavor list'

![ss2](https://github.com/user-attachments/assets/5c835509-79e0-4f37-ab00-3356c743f219)

### Via dashboard

Admin > Compute > Flavors > Create Flavor

![ss](https://github.com/user-attachments/assets/c0613493-096a-4ba1-b2cc-aed968981bfc)

# Tutorial 6: Identities

## Manage Domains

### Create newdomain

Run the following commands

`microstack.openstack domain create --description "mydomain" mydomain`

`microstack.openstack domain list`

![image](https://github.com/user-attachments/assets/71f1c5da-4b8a-4721-b151-9216fa3ca0d0)

![image](https://github.com/user-attachments/assets/95952a21-61ad-4bd4-a369-a409307b81c8)

`microstack.openstack user create --domain mydomain --password admin admin`

`microstack.openstack role add --domain mydomain --user-domain mydomain --user admin admin`

![Screenshot 2024-11-06 115313](https://github.com/user-attachments/assets/fdcdae94-feff-4cf6-a5c7-11cbe9e83f68)

### Log in to new domain

Log out > Enter credentials
- Domain: mydomain
- Username: admin
- Password: admin

Theres no projects in this domain, so ignore error messages. You should get a screen like this

![Screenshot 2024-11-06 115510](https://github.com/user-attachments/assets/a53318d5-3ec0-400b-849f-39870fa7e6f2)

## Manage Roles

`microstack.openstack role create mymember`

`microstack.openstack role list`

![1](https://github.com/user-attachments/assets/2b75944d-4132-4989-b51d-2c5ae0b55fd9)

## Manage Projects

### Via CMD

`microstack.openstack project create --domain mydomain myproject`

`microstack.openstack project list --domain mydomain`

![1](https://github.com/user-attachments/assets/c9a0ba92-3c06-4a79-9c00-513eab0d9b20)

### Via Dashboard

Identity > Projects > Create Project

![1](https://github.com/user-attachments/assets/b09dfafb-2ecb-4ad9-9781-610aa9839f4a)

## Manage users and groups

### Users

Via CMD

`microstack.openstack user create --domain mydomain --password mypass myuser` (DONT USE mypass for a REAL USER)

`microstack.openstack user list --domain mydomain`

![image](https://github.com/user-attachments/assets/521ed1fb-5517-4b4d-8eb0-bc3c53bae6eb)

Via Dashboard

Identity > Users > Create User 

![image](https://github.com/user-attachments/assets/686853dc-619e-4068-b608-bee93611b09c)

### Groups

Via CMD

`microstack.openstack group create --domain mydomain mygroup`

`microstack.openstack group list --domain mydomain`

![image](https://github.com/user-attachments/assets/ecc361cf-fa6d-4c47-a258-b9b6bb0e1963)

Via Dashboard

Identity > Groups > Create Group

![image](https://github.com/user-attachments/assets/b632b872-aa1f-4fff-a9fe-b37f5a77bc6d)

## Manage membership and assignments

### Via CMD

`microstack.openstack group add user --group-domain mydomain --user-domain mydomain mygroup myuser`

`microstack.openstack role add --project myproject --project-domain mydomain --group mygroup --group-domain mydomain mymember`

### Via dashboard

Identity > Groups > Manage Members

![image](https://github.com/user-attachments/assets/f83b8a69-4b04-49a9-b94c-ba561b4e8e50)

Then Add Users

![image](https://github.com/user-attachments/assets/95bd95f5-889a-422e-96b1-c29de7d6f0cf)


Identity > Projects > Manage Members

![image](https://github.com/user-attachments/assets/157dafe4-455a-4a04-8340-930b29d11295)

## Finish setup of admin user

`microstack.openstack role add --project myproject --project-domain mydomain --user admin --user-domain mydomain mymember`
`microstack.openstack role add --project myproject--project-domain mydomain --user admin --user-domain mydomain admin`

You should have access to projects

![image](https://github.com/user-attachments/assets/0640e656-1fbf-4762-bb2e-2f5a4328e954)

# Tutorial 7

## Switch to new user

- Domain: mydomain
- Username: myuser
- Password: mypass

## Manage Global Resources

`microstack.openstack image list`

![image](https://github.com/user-attachments/assets/467b773c-6c70-47da-8cf4-6bafe2388363)

## Manage tenant resources

### Via CMD

`microstack.openstack keypair create --private-key ./newkeypair.pem mykeypair`

`microstack.openstack keypair list`

![image](https://github.com/user-attachments/assets/6d64f141-a1ad-4ccc-9b06-8f91c6193e44)

### Via dashboard

 Project > Compute > Key Pairs > Create Key Pair

![image](https://github.com/user-attachments/assets/dfe1ab81-ece3-4608-b47e-dc809dc8cfbc)

# Tutorial 8

## Network Topology

Project > Network > Network Topology

![image](https://github.com/user-attachments/assets/f8087bdf-2577-45dd-a1f2-d9a66f3d694d)

## Manage Networks

### Via CMD

`microstack.openstack network create mynetwork`

`microstack.openstack network list`

![image](https://github.com/user-attachments/assets/2e8a35e2-30e7-4e86-b1fb-18078ba8fabc)

'microstack.openstack subnet create --network mynetwork --subnet-range 192.168.0.0/24 --allocation-pool start=192.168.0.101,end=192.168.0.200 --dns-nameserver 8.8.8.8 mysubnet

`microstack.openstack subnet list`

![image](https://github.com/user-attachments/assets/053e99c4-f619-4788-a13d-8e53f12171e4)

### Via Dashboard

Project > Network > Networks > Create Network

![image](https://github.com/user-attachments/assets/989f9238-ebf3-47c7-b4dd-034714e3b7c0)

## Routers

### Via CMD

`microstack.openstack router create myrouter`

`microstack.openstack router list`

![image](https://github.com/user-attachments/assets/f1245333-8306-491d-979b-834c6c23bd68)

`microstack.openstack router set --external-gateway external-network myrouter`

`microstack.openstack router add subnet myrouter mysubnet`


### Via Dashboard

Project > Network > Routers > Create Router

![image](https://github.com/user-attachments/assets/88ad4259-a6c7-4aba-96fa-988751258d61)


## Floating IPs

`microstack.openstack floating ip create external-network`
`microstack.openstack floating ip list`

![image](https://github.com/user-attachments/assets/54b4c093-41df-4195-85dd-898e531f55b4)

## Security groups

`microstack.openstack security group create mysecuritygroup`

`microstack.openstack security group list`

![image](https://github.com/user-attachments/assets/96226f87-9034-4252-bfb1-33f312f7e26d)

`microstack.openstack security group rule create --remote-ip 0.0.0.0/0 --dst-port 22:22 --protocol tcp --ingress mysecuritygroup`

`microstack.openstack security group rule list mysecuritygroup`

![image](https://github.com/user-attachments/assets/b6395f9b-8150-4685-824b-971c5b50b5ad)

# Tutorial 9

## Creds

To access the correct dashboard:

1. Domain - Type mydomain
2. User Name - Type myuser
3. Password - Type mypass

## Launch Instancesa

### Via CMD

`microstack.openstack server create --flavor myflavor --image ubuntu --network mynetwork --key-name mykeypair --min 2 --max 2 myinstance
