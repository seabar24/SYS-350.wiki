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

## Image Import

## Reflection