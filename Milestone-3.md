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



