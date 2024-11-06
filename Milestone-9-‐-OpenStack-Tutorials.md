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

`microstack.openstack domain create --description "NewDomain" newdomain`

`microstack.openstack domain list`

![1](https://github.com/user-attachments/assets/2454e86c-9ef9-4770-b9f5-0efe5cc19299)

`microstack.openstack user create --domain newdomain --password admin admin`

`microstack.openstack role add --domain newdomain --user-domain newdomain --user admin admin`

![Screenshot 2024-11-06 115313](https://github.com/user-attachments/assets/fdcdae94-feff-4cf6-a5c7-11cbe9e83f68)

### Log in to new domain

Log out > Enter credentials
- Domain: newdomain
- Username: admin
- Password: admin

Theres no projects in this domain, so ignore error messages. You should get a screen like this

![Screenshot 2024-11-06 115510](https://github.com/user-attachments/assets/a53318d5-3ec0-400b-849f-39870fa7e6f2)

## Manage Roles

`microstack.openstack role create newmember`

`microstack.openstack role list`

![1](https://github.com/user-attachments/assets/2b75944d-4132-4989-b51d-2c5ae0b55fd9)

## Manage Projects

### Via CMD

`microstack.openstack project create --domain newdomain newproject`

`microstack.openstack project list --domain newdomain`

![1](https://github.com/user-attachments/assets/c9a0ba92-3c06-4a79-9c00-513eab0d9b20)

### Via Dashboard

Identity > Projects > Create Project

![1](https://github.com/user-attachments/assets/b09dfafb-2ecb-4ad9-9781-610aa9839f4a)

## Manage users and groups

### Users

Via CMD

`microstack.openstack user create --domain newdomain --password newpass newuser` (DONT USE newpass for a REAL USER)

`microstack.openstack user list --domain newdomain`

Via Dashboard

Identity > Users > Create User 

### Groups

Via CMD

`microstack.openstack group create --domain newdomain newgroup`

`microstack.openstack group list --domain newdomain`

Via Dashboard

Identity > Groups > Create Group


