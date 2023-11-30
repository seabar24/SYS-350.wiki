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


