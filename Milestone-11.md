## Windows 11 Installment

This will be replacing the previously configured ESXi Host on the superX assigned to us.

Using [RUFUS](https://rufus.ie/en/), we will be uploading a Windows 2019 Server ISO to a USB thumbstick, and directly connecting that to our Server Rack.

The Windows ISO file can be found at http://192.168.7.240/isos or http://192.168.7.241/isos.

Once downloaded, setup the RUFUS similar to this:

![image](https://github.com/seabar24/SYS-350/assets/71162295/841dab7d-c83a-4253-90e4-9b5a75b465a2)

Once the USB is connected to the Server Rack, reboot your via your IPMI and spam `F11` to get to the Boot Menu.

Select the UEFI Thumbstick Install > 

## Hyper-V Install
Once the Windows Server is up, install Hyper-V via the Server Manager > Add Roles and Features > Server Roles > `Hyper-V`.

![image](https://github.com/seabar24/SYS-350/assets/71162295/ece85457-ef87-485a-9c4f-fdbf67573b82)

This will automatically set the other roles and features for Hyper-V so just continue to Install.

Once the Install is finished, go within Server Manager to the Hyper-V > right-click and go to `Hyper-V Manager`

![image](https://github.com/seabar24/SYS-350/assets/71162295/99d58025-f693-4602-9494-26fbebba32a7)

Select `Virtual Switch Manager` on the right-hand menu within the Hyper-V's Server:

![image](https://github.com/seabar24/SYS-350/assets/71162295/beecec8f-e371-4393-b7e6-c24c89d29102)

From here, you are going to rename the existing Ethernet connection to `HyperV-WAN` and create a new switch called `LAN-INTERNAL` making it an Internal network.

To create the new switch, select `New virtual network switch` at the top and then select `Internal` > `Create Virtual Switch`.

From there, rename the Internal Switch to `LAN-INTERNAL`.

![image](https://github.com/seabar24/SYS-350/assets/71162295/95b070d0-52d0-4954-9824-1f6c33f8e00e)

Apply and click 'Ok' to save the Virtual Switches.

Then go to `Local Server` in Server Manager and configure the Server similar to this:

![image](https://github.com/seabar24/SYS-350/assets/71162295/e1add7c5-c533-424f-becd-b1d870fe2d2b)

Make sure `Remote Desktop` is enabled and `HyperV-WAN` has an IPv4 Static Address.

## WAC Install

To install the Windows Admin Center (WAC), I decided to go to the https://aka.ms/WACDownload site and download the install wizard from there.

Go through the default wizard setup for the WAC and then traverse to your Hyper-V IP Address. From there, sign-in with your credentials.

![image](https://github.com/seabar24/SYS-350/assets/71162295/dd2fe52a-8bad-4802-872b-8edfd3398680)

This will take you to you WAC page. You can manage your Hyper-V from this site instead of Server Manager.

![image](https://github.com/seabar24/SYS-350/assets/71162295/2c3b2727-96c7-48ff-bc4a-af050c30f590)

## pfsense VM

Within the HyperV Server, you can download the pfsense ISO from http://192.168.7.241/isos.

Once downloaded, go within the Hyper-V Manager and choose `New` > `Virtual Machine` and went through the wizard to complete setting up the VM.

![image](https://github.com/seabar24/SYS-350/assets/71162295/13965ed2-5094-4eb3-95fa-bdc43fb7d67e)

Name `fw-super1`

![image](https://github.com/seabar24/SYS-350/assets/71162295/19d70033-0ef4-4ea3-9818-56ec56a553a8)

Specified `Generation 2`

![image](https://github.com/seabar24/SYS-350/assets/71162295/6a2ff210-58f9-4d1f-9ade-69a79692950e)

Assigned default memory

![image](https://github.com/seabar24/SYS-350/assets/71162295/372b209d-2128-493c-ad16-078cafa769da)

Assigned Network HyperV-WAN (will add a second network adapter later on)

![image](https://github.com/seabar24/SYS-350/assets/71162295/17ded827-6a66-4ac2-a0c8-583c4bd057b3)

Select `Create a virtual hard disk` and keep it the default

![image](https://github.com/seabar24/SYS-350/assets/71162295/ca9870fa-f3d3-44bf-90a6-14afa1faea04)

For installation options, select `Install an operating system from a bootable image file` and select the pfSense file

![image](https://github.com/seabar24/SYS-350/assets/71162295/c3663280-03d6-4826-abc7-2a473ae06b90)

Click `Finish` and your VM is created

![image](https://github.com/seabar24/SYS-350/assets/71162295/40f15c39-fc63-4afa-bdcf-83ae94e123b9)

Go within the `Settings...` of the VM and follow a similar configuration

![image](https://github.com/seabar24/SYS-350/assets/71162295/55ef6438-fbc5-4ade-b1e7-c9a361a4c069)

`Power On` and wait for the install to finish.

`Connect...` to window into the VM and start configuring the pfsense similar to below:

![image](https://github.com/seabar24/SYS-350/assets/71162295/d69dff20-b08a-40cc-9e2d-50da7dc4b344)
- WAN being the IP Address from the Network Assignments
- LAN being a static address chosen
- WAN Upstream Gateway should be room gateway within Network Assignment 

We'll finish setting up the pfsense in the Windows 11 VM Creation.

## Windows 11 VM

I went within the Hyper-V Server to https://developer.microsoft.com/en-us/windows/downloads/virtual-machines/.

From here, I choose to download for HyperV and once the download was finished, unzipped the file to the `WinDev2311Eval.HyperV`.

![image](https://github.com/seabar24/SYS-350/assets/71162295/2f1390e1-fc49-49c0-bdfa-a7f84665bf63)

Go to Hyper-V Manager and select `New` > `Virtual Machine`

Named the VM `Windows11-Super1`

![image](https://github.com/seabar24/SYS-350/assets/71162295/6723cb65-eda4-468c-af64-6e16fbeefbda)

Specified `Generation 2`

![image](https://github.com/seabar24/SYS-350/assets/71162295/73eee438-959a-4286-b574-60a07c99fcd8)

Assigned Memory

![image](https://github.com/seabar24/SYS-350/assets/71162295/2e45ae2e-be44-4ca6-8dd8-a20efe0b89b7)

Set Network to `LAN-INTERNAL`

![image](https://github.com/seabar24/SYS-350/assets/71162295/495ad94c-07f3-41fb-9fa7-666062f286c7)

Finally, set the Virtual Hard Disk to your `WinDev2311Eval`.

![image](https://github.com/seabar24/SYS-350/assets/71162295/12514036-9fa1-40bc-9853-22175b672709)

Then click `Finish` making sure everything looks similar to below:

![image](https://github.com/seabar24/SYS-350/assets/71162295/989acc88-2761-4936-a38b-690520b96da0)

Click `Power On` and wait for the setup for the VM to complete. Once done, go over to the bottom right task bar and select the `All Settings` option within the `Network Internet Access` area.

![image](https://github.com/seabar24/SYS-350/assets/71162295/042e19e2-1809-4a0a-8b8b-3695fe8e88fa)

Go to `Network & internet` > `Ethernet` > And then configure IPv4 address similar to below:

![image](https://github.com/seabar24/SYS-350/assets/71162295/a4bb6425-3757-40a3-b7c4-03e5ec07088d)

### pfsense Setup

Traverse to the LAN IP Address of your pfsense within the Windows 11 VM.

Use the default credentials for pfsense and go through the setup wizard.

Make sure to set the follow:
- Hostname: fw-super1
- Domain: sean.local
- Primary/Alternate DNS: 192.168.4.4, 192.168.4.5
- Uncheck `Block bogon networks`

Finish and reload firewall and you should be all setup with your Windows 11 VM