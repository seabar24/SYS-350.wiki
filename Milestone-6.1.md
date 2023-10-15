## Creating NFS Datastore

To create a NFS Datastore within vcenter, you need to first go over to the Datastore tab within Inventory. From there you right-click `your host` > `Storage` > `New Datastore`

![image](https://github.com/seabar24/SYS-350/assets/71162295/ab55133d-d5bd-49e9-8828-966bd6c68c33)

From here, you are going to set the Datastore to a `NFS` Datastore type and configure the Datastore similar to this:

![image](https://github.com/seabar24/SYS-350/assets/71162295/9f4866ad-8538-4502-bdf0-7e2b65532bb8)

## Setting Permissions to folders

To set permissions, you must first create a folder for your Datacenter. Go within `Inventory` > `Hosts and Templates` > right-click on your Datacenter > `New Folder`. From here you can choose whichever folder you want, for the purpose of this lab I went with `New VM and Template Folder...` to move VMs into the folders.

![image](https://github.com/seabar24/SYS-350/assets/71162295/42609d3b-1ac1-463f-84d7-23c3bd9fc8de)

Right-click on the Folder and choose `Add Permissions`.

![image](https://github.com/seabar24/SYS-350/assets/71162295/528f4b1f-13f9-432b-a2f1-d6bf4b47c394)

From here you can set certain permissions for AD Users, Groups, and anyone within your Domain. This example shows a subfolder within the main folder for an AD-User named `alice` that is part of the `sys350-power-user` with the role of `Virtual machine power user (sample)`.

![image](https://github.com/seabar24/SYS-350/assets/71162295/25fa657f-31ac-44bc-aa82-dcf72c6b153e)

## Changing Roles

Go within the `Administration` tab on the left side and go over to roles. From here you can create a new role, clone a role, edit, or delete a role. In this example below I cloned `Virtual Machine console power` and named it `Virtual Machine console no power`. From here I changed the roles this had by editing the cloned role.

![image](https://github.com/seabar24/SYS-350/assets/71162295/ebb15e5b-4faf-4a98-a6bd-336a97533cc4)

This example shows that the `Power On` and `Power Off` are unchecked. This will mean anyone with the role of `Virtual Machine console no power` will not have the ability to turn on or off virtual machines within their folder.

**This can be found through 'see more privileges' on the right menu with `Edit Role`**



