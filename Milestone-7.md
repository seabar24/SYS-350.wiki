## Milestone 7 Recording

* [Milestone 7 Recording](https://drive.google.com/file/d/1KgWZM-wyjzDTvcjutH8_AHGLDh67VrXM/view?usp=sharing)

## New Networks

Go within ESXi Host and on the left side select `Networking`. 

Go over to `Virtual Switches` and `Add Standard Virtual Switch`. Keep the settings to default as shown here:

![image](https://github.com/seabar24/SYS-350/assets/71162295/6601b797-793d-400c-899f-76c162e00f3d)

Create your new virtual switch. Then move over to `Port Groups`. From there `Add Port Group` and set it to the default settings shown here: 

![image](https://github.com/seabar24/SYS-350/assets/71162295/cbbf7e97-14a9-4a2d-b8bb-4e3423a203dc)

Set the `Virtual Switch` to the virtual switch you made. And name it the same as that virtual switch.

From here, you are going to add a new `Network Adapter` within the settings of the `pfsense` Virtual Machine. Set it to your new network.

![image](https://github.com/seabar24/SYS-350/assets/71162295/cdc4542d-b209-41a5-a98e-36a49b7af78d)

Finally, you are going to go within the `pfsense` Virtual Machine and assign the Network Interfaces for each network accordingly, set the IP Address for the new network, and then visit http://x.x.x.x replacing the x's with your network's IP Address. From there you are going to setup the firewall rules.

![image](https://github.com/seabar24/SYS-350/assets/71162295/55f15456-af00-43be-b2c2-779e74daa94d)

## Firewall Settings

Once you're in the pfsense for your network, login with your same credentials from the original setup of pfsense.

Go to `Firewall` > `Rules` and setup each network similar to what is below.
### WAN
![image](https://github.com/seabar24/SYS-350/assets/71162295/fd6fc277-b5c2-4456-9643-fc8c32f66793)

### LAN
![image](https://github.com/seabar24/SYS-350/assets/71162295/1c72ef60-66c2-48bc-bfd1-689a019f3dc7)

### DMZ
![image](https://github.com/seabar24/SYS-350/assets/71162295/5c4110eb-4463-470c-ba77-42ca825c732b)

### MGMT
![image](https://github.com/seabar24/SYS-350/assets/71162295/d45a0afd-fdd6-4c54-912b-f0df7eae53fb)

### Port Forwarding

Go to `Firewall` > `NAT` and create the following rules for `Port Forwarding`:

![image](https://github.com/seabar24/SYS-350/assets/71162295/1d83c463-8c29-4ee1-9a7c-ae58a07b7a84)

## Netplan Configuration

A quick update/refresher on setting up Netplan.

First, go within the Vm you are setting up the Netplan for and log-in.

From there you are going to run the command:

`sudo netplan generate`
or
`netplan generate`

This will then generate a default netplan config file to setup your IP connection.

![image](https://github.com/seabar24/SYS-350/assets/71162295/7945f6dc-5396-4e47-a7f4-e976e7c8e199)

The netplan file you'll want to edit is the `00-installer-config.yaml`. Edit it similar to this:

![image](https://github.com/seabar24/SYS-350/assets/71162295/8fe048c3-12a1-49a7-b447-ac524b37c58c)

Change the IP Address, gateway address, DNS and search (Domain) to what you desire for your network.

Once finished, run the command `netplan apply` and your VM should have an IP Configured! Check by doing an `ip addr` to see the configuration from your netplan file.

![image](https://github.com/seabar24/SYS-350/assets/71162295/b0c82b49-069a-466d-a58c-e6642b4725ec)

### Optional VMware Config from Netplan

This may or may not have anything to do with the Netplan Config, so if setting up the `00-installer-config.yaml` doesn't work, you may want to edit `99-netcfg-vmware.yaml` similar to this:

![image](https://github.com/seabar24/SYS-350/assets/71162295/14273303-4f09-4694-82de-cf80589680d3)

Similar to netplan setup, run a `netplan apply` after editing the file.