## KVM Virtual Manager Setup
First is to install the KVM Virtual Machine Manager using the following commands:

`sudo apt install qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils`

`virtinst virt-manager`

`sudo systemctl is-active libvirtd`

Within Openstack, add yourself to the `libvirt` group using the command:

`sudo usermod -aG libvirt seancole` 
 - Replacing seancole with your username

From there, run the command `sudo virt-manager` in your terminal to get to the KVM:

![image](https://github.com/seabar24/SYS-350/assets/71162295/da0e6337-4e0a-4fa2-9ba0-a27e23557fd2)

## Windows Image Creation/Setup
To get the Windows Image Setup, first you must download the Windows Server ISO file.

You can either download within the Ubuntu box from https://192.168.7.241/isos/ or https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso.

From there, go to File > "New Virtual Machine". From here go through the wizard for setting up the Windows ISO.

![image](https://github.com/seabar24/SYS-350/assets/71162295/e22e5ccc-001e-4d72-b000-6e457f0f58d7)

Select your Windows ISO file from the "Browse" for Choose ISO or CDROM

![image](https://github.com/seabar24/SYS-350/assets/71162295/a4ce4159-b296-4586-a1aa-42f0b8dd9193)

Set the Memory and CPU similar to this:

![image](https://github.com/seabar24/SYS-350/assets/71162295/c1adf926-84a7-4018-8552-8d6be01aa6ec)

Then select "Select or create custom storage" > Manage > '+' next to Volumes and create a storage volume similar to the screenshot:

![image](https://github.com/seabar24/SYS-350/assets/71162295/257da94e-f3de-4ac2-8ed6-2d9b6e9bcf7f)

Save and make sure to choose the newly created volume as your storage volume. 

Finally, name your VM and click "Finish". Make sure that "Customize configuration before install" is checked.

![image](https://github.com/seabar24/SYS-350/assets/71162295/2d27c6a7-c871-4332-acd5-e4ab3af93765)

Edit the configuration for the VM similar to this:

![image](https://github.com/seabar24/SYS-350/assets/71162295/33e22edc-8b6c-4c6f-be7c-e94fd4fe490f)

### Windows Install

Install Windows Server as `Windows Server 2019 Standard Evaluation (Desktop Experience)`

![image](https://github.com/seabar24/SYS-350/assets/71162295/9a204b7c-952a-4597-af29-dcf70e30e604)

Continue on and select `Customer Install` for installation type. And from there you are gonna select `Load Driver`

From here, select the `2k19` Driver

![image](https://github.com/seabar24/SYS-350/assets/71162295/35d6010f-88c8-463c-bf8d-2220cebd68fb)

From there, select the unallocated space created from the Driver

![image](https://github.com/seabar24/SYS-350/assets/71162295/66e8ea9c-7040-4522-8e61-9a08c1e3acf2)

Finish the install and set the Administrator credentials and sign into your Windows VM

From here, set do the following:

![image](https://github.com/seabar24/SYS-350/assets/71162295/4668c652-d2d9-42d8-b96d-8a68749de95f)

- Firewall rules command: 

- Remote Desktop - `Enable-NetFirewallRule -name RemoteDesktop-UserMode-In-TCP`

`Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -name "fDenyTSConnections" -value 0`

## Image Import

Copy the Windows 2019 Image from `/var/lib/libvirt/images` to somewhere else within the image process. I choose /Desktop

`sudo cp /var/lib/libvirt/images/win2k29.raw ~/Desktop`  

`sudo chown seancole:seancole ~/Desktop/win2k19.raw`

![image](https://github.com/seabar24/SYS-350/assets/71162295/8fac0ce7-3c7d-41c7-9eb8-0a3d08c56055)

For this Instance creation it is done through GUI.

Before creating the Instance, make sure you have the following Network and Server Groups:

![image](https://github.com/seabar24/SYS-350/assets/71162295/2a9b268a-486c-4f1d-8ef9-6730d5765171)

- SYS350-1 is the instances Internal Network
- Connected to the SYS350 Router that also connects out to the external network

Go within `Network` > `Floating IPs` and select `Allocate IP to Project` and set the Pool as `external`

![image](https://github.com/seabar24/SYS-350/assets/71162295/4ca3ea87-6b5a-4be5-9e05-6223e7f6af87)

Within `Project` > `Network` > `Security Groups` make a new Security Group and add rules similar to this:

![image](https://github.com/seabar24/SYS-350/assets/71162295/16e4884e-e7ac-40ae-adaf-4ebf901de847)

Within the terminal, create a new Flavor using this command:

`microstack.openstack flavor create --ram 4096 --disk 30 --vcpus 2 SYS350Flavor`
- `SYS350Flavor` can be named anything you want it to be
- *Make sure disk size is AT LEAST above 25, this gave issues when creating the Instance due to there being no size for Flavor*

Once you are done with those, go over to `Project` > `Compute` > `Instances` and create a similar Instance to this:

![image](https://github.com/seabar24/SYS-350/assets/71162295/41961a11-82de-4253-9353-cf6cdf3e0ea4)

Then to retrieve the password for the Instance, and have it appear in the GUI, go to the terminal and traverse to the following location:

![image](https://github.com/seabar24/SYS-350/assets/71162295/01ff7536-4980-4e56-a6aa-c80c02b418c1)

- Edit the file so that the bottom line is:
`OPENSTACK_ENABLE_PASSWORD_RETRIEVE = True`
- And the restart `microstack.horizon-uwsgi`

![image](https://github.com/seabar24/SYS-350/assets/71162295/8dd69bdb-9ebc-47ef-a3e6-d99cb26203c1)

And from there, if you check the Instances menu and click the arrow next to `Start Instance`. You should see `Retrieve Password`

![image](https://github.com/seabar24/SYS-350/assets/71162295/e2780709-dbda-4146-b30e-7c97bb6e6481)

## Reflection

This felt a lot more unintuitive and harder than trying to deploy in vSphere. There was a lot more leg work and thought I had to put in order to actually get it up and running successfully. For instance, Cole and I ran into the problem of having the key pairs, but it wouldn't take it through command line, so we switched to GUI and added them manually through the GUI. The medium flavor didn't have enough space for the Instance creation and was causing a weird error, this was solved by creating a new flavor and making it larger than the size of the Windows raw. There was a lot to go into and a lot to document.