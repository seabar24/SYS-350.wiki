## Parent Disk

Download Ubuntu-22.04 (Live Server) from http://192.168.7.241/isos and prepare to create VM in HyperV

Make a VM similar to this configuration:

![image](https://github.com/seabar24/SYS-350/assets/71162295/b4e85c10-2466-4719-bcc4-3aefea7b161c)

- At least 2 GiB in RAM
- Network: HyperV-WAN
- DVD Drive: ubuntu-22.04-live-server

Power on the VM and go through the Ubuntu Install. This will take a bit, ~10 mins

Once that's done, login and run the following [script](https://github.com/gmcyber/480share/blob/master/hyperv-ubuntu-sealer.sh) and wait for it to complete. This will prepare the VM for Cloning.

Power down the machine and create a "snapshot" by right-click the VM and selecting `Checkpoint`

![image](https://github.com/seabar24/SYS-350/assets/71162295/cdc77323-0a39-4603-88a8-dd25b254aead)

Traverse to `C:\Users\Public\Documents\Hyper-V\Virtual hard disks` and you will be able to find you VM's Hard Disks

![image](https://github.com/seabar24/SYS-350/assets/71162295/3c98c0eb-0e61-4815-87c4-6a3fcc9aa9a9)

Set the Ubuntu VM's Hard Disk to `Read-Only` within the properties.

![image](https://github.com/seabar24/SYS-350/assets/71162295/588b4e40-6a64-41f9-995f-98aa6865d1a8)

## Child Disk

Within Hyper-V Manager, go to your Super > `New` > `Hard Disk` and go through the creation until "Choosing Disk Type" and select `Differencing`

![image](https://github.com/seabar24/SYS-350/assets/71162295/0660a138-3745-45d2-91a0-c99775dd7e4b)

- Name the child disk to whatever you want
- Configure the Disk based off the previous Ubuntu Hard Disk

![image](https://github.com/seabar24/SYS-350/assets/71162295/4cc65c29-37e9-4429-bccb-22f089a94c3d)

Click `Finish` and then the Child Disk will be created. You can view it at in the same location as the Parent Hard Disk.

![image](https://github.com/seabar24/SYS-350/assets/71162295/9c692270-8da2-46d7-92df-7de0ff8c535a)

## Powershell Automation

Go to Powershell within your Hyper-V Server and enter Administrator mode.

From there, you can enter the following command to get a list of Hyper-V Commands to use:

`Get-Command -Module hyper-v | Out-GridView`

![image](https://github.com/seabar24/SYS-350/assets/71162295/4e874f42-6fda-4c4d-828d-8e6c4791f769)

To Stop a VM via Powershell, run the command:

`Stop-VM -Name ____`

- Replace ____ with the name of the Vm you wish to stop

To Create a Checkpoint for a VM via Powershell, run the command:

`Checkpoint-VM -Name X -SnapshotName Y`

- Replace X with the name of the VM
- Replace Y with the Snapshots Name

![image](https://github.com/seabar24/SYS-350/assets/71162295/b63076c6-2ba9-442c-a4d9-79ecaf8846ac)

To Start a VM via Powershell, run the command:

`Start-VM -Name X`

- Replace X with the name of the VM you want to start

To change the network a VM via powershell, run the command:

`Connect-VmNetworkAdapter -VMName X -Switchname Y`

- Replace X with the name of the VM
- Replace Y with the network you want to change to

![image](https://github.com/seabar24/SYS-350/assets/71162295/89160e10-0a28-4fc8-83bb-a288120980a2)

### Linked Clones Automation

[LinkedClones.ps1](https://github.com/seabar24/SYS-350/blob/Home/LinkedClones.ps1)
> Script for automating process of creating Linked Clones.

> VM Name, VHDX file Path, and SwitchName are Hardcoded to my environment.

## Reflection

My reflection on this and how it was done with pyvmomi was that this was a lot easier to automate compared to pyvmomi. In pyvmomi, it would be several hundred lines of code and require more parameters to actually get working. As well as having an understanding of python to program it. With Powershell, since it's a part of Windows like Hyper-V, it all worked seamlessly and was straightforward.