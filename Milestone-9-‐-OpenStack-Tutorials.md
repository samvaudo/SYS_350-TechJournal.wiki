Video Coverage 

[Here](https://drive.google.com/file/d/1ztiyN0V2TiEsWfldSXR2ihjacYw_hfZW/view?usp=drive_link)

Based on [https://ubuntu.com/openstack/tutorials](https://ubuntu.com/openstack/tutorials)

# Tutorial 3: Services 

## List OpenStack Services

`microstack.openstack catalog list`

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

`microstack.openstack flavor list`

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

![image](https://github.com/user-attachments/assets/5ec80e6f-7813-4a91-8ed8-a33f043e0133)

`microstack.openstack user create --domain mydomain --password admin admin`

`microstack.openstack role add --domain mydomain --user-domain mydomain --user admin admin`

![image](https://github.com/user-attachments/assets/76033e9b-4a94-4c59-9904-8df8fbfcb218)

### Log in to new domain

Log out > Enter credentials
- Domain: mydomain
- Username: admin
- Password: admin

![image](https://github.com/user-attachments/assets/a468c586-7903-428c-9301-d920e21be562)

Theres no projects in this domain, so ignore error messages. You should get a screen like this

![image](https://github.com/user-attachments/assets/f2008295-fa9b-4b84-82dd-f45567b5e1f2)

## Manage Roles

`microstack.openstack role create mymember`

`microstack.openstack role list`

![image](https://github.com/user-attachments/assets/17a3015f-2fc5-4940-a3aa-7dbecfe98f34)

## Manage Projects

### Via CMD

`microstack.openstack project create --domain mydomain myproject`

`microstack.openstack project list --domain mydomain`

![image](https://github.com/user-attachments/assets/b7f946ed-c697-4e3f-bd9a-43003b8f2c44)

### Via Dashboard

Identity > Projects > Create Project

![image](https://github.com/user-attachments/assets/6af1eeba-c3b5-4746-9792-065032a123d3)

## Manage users and groups

### Users

Via CMD

`microstack.openstack user create --domain mydomain --password mypass myuser` (DONT USE mypass for a REAL USER)

`microstack.openstack user list --domain mydomain`

![image](https://github.com/user-attachments/assets/fa7f505d-166d-4171-9586-b5a721550953)

Via Dashboard

Identity > Users > Create User 

![image](https://github.com/user-attachments/assets/1d8ff939-8506-4444-8aa8-1010720e14e3)

### Groups

Via CMD

`microstack.openstack group create --domain mydomain mygroup`

`microstack.openstack group list --domain mydomain`

![image](https://github.com/user-attachments/assets/c07eef76-0485-4f25-ae79-3ce147afc879)

Via Dashboard

Identity > Groups > Create Group

![image](https://github.com/user-attachments/assets/e094a794-65f8-4845-9515-c0d9e2108079)

## Manage membership and assignments

### Via CMD

`microstack.openstack group add user --group-domain mydomain --user-domain mydomain mygroup myuser`

`microstack.openstack role add --project myproject --project-domain mydomain --group mygroup --group-domain mydomain mymember`

### Via dashboard

Identity > Groups > Manage Members

![image](https://github.com/user-attachments/assets/6c045878-6223-4073-8858-6b4f150efd16)

Then Add Users

![image](https://github.com/user-attachments/assets/fb759d12-7b26-4bba-b99b-65f7a7aac399)

Identity > Projects > Manage Members

![image](https://github.com/user-attachments/assets/54fb9149-c713-4bc0-af13-c92ceb5b9742)

## Finish setup of admin user

`microstack.openstack role add --project myproject --project-domain mydomain --user admin --user-domain mydomain mymember`

`microstack.openstack role add --project myproject--project-domain mydomain --user admin --user-domain mydomain admin`

You should have access to projects

![image](https://github.com/user-attachments/assets/bcfae291-fab1-462c-95d4-ae1d053b0dc0)

# Tutorial 7

## Switch to new user

- Domain: mydomain
- Username: myuser
- Password: mypass

![image](https://github.com/user-attachments/assets/2dc040a1-3a66-461c-84a2-13aeff1fd2b3)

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

![image](https://github.com/user-attachments/assets/2bda981f-7a91-4041-b5f9-c5da78b2abea)

# Tutorial 8

## Network Topology

Project > Network > Network Topology

![image](https://github.com/user-attachments/assets/dea728b9-db15-4d86-9d9f-9e832cf0a05b)


## Manage Networks

### Via CMD

`microstack.openstack network create mynetwork`

`microstack.openstack network list`

![image](https://github.com/user-attachments/assets/2d188c6b-9818-4f76-a97c-47cdcd2e09e5)


`microstack.openstack subnet create --network mynetwork --subnet-range 192.168.0.0/24 --allocation-pool start=192.168.0.101,end=192.168.0.200 --dns-nameserver 8.8.8.8 mysubnet`

`microstack.openstack subnet list`

![image](https://github.com/user-attachments/assets/db95f88a-f92c-44bd-9ab9-fd235389b0d8)


### Via Dashboard

Project > Network > Networks > Create Network

![image](https://github.com/user-attachments/assets/c9f323cb-12d1-41e0-bf1f-3745712ac7e8)


## Routers

### Via CMD

`microstack.openstack router create myrouter` (in this instance its router2 given that there are errors with naming it myrouter)

`microstack.openstack router list`

![image](https://github.com/user-attachments/assets/3c494fb9-fee9-4447-8c27-9d3fd98bb917)

`microstack.openstack router set --external-gateway external router2`

`microstack.openstack router add subnet router2 mysubnet`


### Via Dashboard

Project > Network > Routers > Create Router

![image](https://github.com/user-attachments/assets/504705d3-8793-4061-b902-a5b6f57efa38)


## Floating IPs

`microstack.openstack floating ip create external-network`
`microstack.openstack floating ip list`


## Security groups

`microstack.openstack security group create mysecuritygroup`

`microstack.openstack security group list`


`microstack.openstack security group rule create --remote-ip 0.0.0.0/0 --dst-port 22:22 --protocol tcp --ingress mysecuritygroup`

`microstack.openstack security group rule list mysecuritygroup`


# Tutorial 9

## Creds

To access the correct dashboard:

1. Domain - Type mydomain
2. User Name - Type myuser
3. Password - Type mypass

## Launch Instances

### Via CMD

`microstack.openstack server create --flavor myflavor --image ubuntu-focal --network mynetwork --key-name mykeypair --min 2 --max 2 myinstance`

![image](https://github.com/user-attachments/assets/d01c44d1-ed4e-437c-9e24-6c5a28eab182)

`microstack.openstack server list`

![image](https://github.com/user-attachments/assets/3f8a3d67-5510-448b-952b-4b9fdaf1a45a)

### Via Dashboard

Project > Compute > Instances > Launch Instance

![image](https://github.com/user-attachments/assets/97aa1e04-bf24-4848-b561-4ee3bfbe4ea1)

## Floating IP associate

### Via CMD
`IP=$(microstack.openstack floating ip list | tail -n 2 | head -n 1 | awk '{print $4}')`

`microstack.openstack server add floating ip myinstance-1 $IP`

### Via Dashboard

 Project > Compute > nstances > Actions > Associate Floating IP

![image](https://github.com/user-attachments/assets/50bcdf3a-d04c-4b79-a288-6f3fb07bc909)

## Security Group


### Via CMD

`microstack.openstack server add security group myinstance-1 mysecuritygroup`

### Via Dashboard

Project > Compute > Instances > Actions > Edit Security Groups

![image](https://github.com/user-attachments/assets/7c71b1ed-4af1-4ebb-8958-1275fe3437bc)


## Delete Instances

### Via CMD

`microstack.openstack server delete myinstance-2`

Project > Compute > Instances > Actions > Delete Instance

![image](https://github.com/user-attachments/assets/95dbb6da-a18c-4579-a109-7b1e52d89185)


