## Nested Virtualization
- Start by adding new entries for DNS in AD350
- nested1: `10.0.17.20`
- nested2: `10.0.17.30`
- nested3: `10.0.17.40`
### Autostart in ESXi Host
- In the Virtual Machines, select each VM individually and go to Actions>Autostart>Enable.
- The Order for startup should be: pfsense, mgmt1, AD-350, and vcenter.
- Go to Manage>System>Autostart. Edit the settings to Enable Host for Autostart and confirm that the order is correct.

![image](https://github.com/seabar24/SYS-350/assets/71162295/92fd6feb-a0d9-4238-a47e-d2c7592b1711)
### 3 ESXi Virtual Appliances
- Go within vCenter and Deploy OVF Template for your `superx.yourname.local`.
- You can either download the ESXi OVA Template file or use one of the following 2 links based off your super #.
- http://192.168.7.241/ovas/Nested_ESXi7_Template.ova if super is **ODD**. http://192.168.7.240/ovas/Nested_ESXi7_Template.ova if super is **EVEN**.
- Name first VM `nested1`.
- Set Storage to Datastore2 and have it 'Thin Provisioned'.
- Set root password for ESXi VM and have network settings similar to this:

![image](https://github.com/seabar24/SYS-350/assets/71162295/268dcc31-dac3-4c1f-b9ab-d2a63ec516f5)

- Repeat the same steps for nested2 and nested3, but changing the IP for both.

- Next, go back into ESXi Host and change the 350-Internal Settings and change the security to 'Accept' for 'Promiscuous mode' and 'Forged transmits'.

![image](https://github.com/seabar24/SYS-350/assets/71162295/ad702e7d-b953-41cf-9077-9ce7fb65b28e)

- Go back to vCenter and try adding the nested vms to Hosts. (Make sure that the nested vms are powered on).
- Use ESXi VM Credentials and continue to add them to Hosts. Keep everything as the default.

![image](https://github.com/seabar24/SYS-350/assets/71162295/0d6a11a9-5d87-45ad-a7ca-e72e86987e28)

## Templates
- Setup DHCP Server on either AD or Pfsense. I decided to do AD and set the Address pool to the 10.0.17.0 network and the pool to .100-.200. Setting Default gateway towards Pfsense and DNS as AD.

![image](https://github.com/seabar24/SYS-350/assets/71162295/dd4aba54-8b2a-4b5d-a294-849b51fc9136)

- From mgmt1, SSH into your `superx.yourname.local` and traverse to your Datastore 2. 
- Do a `wget` for http://192.168.7.241/isos/ubuntu-22.04-live-server-amd64.iso for **ODD** number. And http://192.168.7.241/isos/ubuntu-22.04-live-server-amd64.iso for **EVEN**.

- Go through the VM Creation under `super1.sean.local` and make a new VM called `ubuntu-yourname`.

Make the VM according to these crieterias:

![image](https://github.com/seabar24/SYS-350/assets/71162295/694901b6-e91d-48c8-9c75-460befc03719)

- Set the Datastore iso to the `ubuntu-22.04-live-server-amd64.iso` and go through the install/update.

- Install (normal) Ubuntu
- Default for everything else
- Add a User called `deployer` w/ a password
- Finish up by waiting for install to complete. (There may be trouble when trying to do install, if so try rebooting/stopping update and then once rebooted, try logging in.)
- install open-vm-tools
- install perl if it's not already installed
- Power down the VM and take a snapshot called "Base". This will be used as the template for ubuntu machines.

- Next, right-click on the VM and choose `Template` > `Convert to Template`.
- From here, we are going to create an ubuntu specification under VM Customization Specifications. (`Menu at Top Left` > `Policies and Profiles` > `VM Customization Specifications`).

- Create the VM Customization Specifications according to this:

![image](https://github.com/seabar24/SYS-350/assets/71162295/e25f05ac-26bf-4b50-9e9f-692eb1286801)

## Trouble in Lab

The most trouble I had during this lab was during the Ubuntu-22.04 install and creating template. Every time I would try to finish the install, it would start to loop a certain part of the install and never exit it. Even when selecting the option to reboot/cancel update, it wouldn't stop looping. Talking with Ryan about it, there may be issues with the mirrors from the Ubuntu ISO. I was unable to to try and fix this issue, so I continued past doing the proper install of the VM, and cloned it to learn more about the process of creating templates. 