## Enabling SSH for ESXi
- Go within ESXi and head over to this setting:
![image](https://github.com/seabar24/SYS-350/assets/71162295/51eaad34-af24-4681-8b63-69bf185016fd)

- From there, you are going to start TSM-SSH. This will enable SSH for the VM's to reach ESXi.

![image](https://github.com/seabar24/SYS-350/assets/71162295/7a0a07e8-8fb7-4a91-8de2-a24085b4c959)

- Traverse to datastore via `vmfs`>`volumes`>`datastore2-super#`
- Within `datastore2-super#`, go within ISO Folder and do a wget for the VMware and Windows Server 2019.
- This is done from http://192.168.7.240/isos if super # is EVEN. http://192.168.7.241/isos if super # is ODD.
- Once done, ISO folder should have both ISOs downloaded:

![image](https://github.com/seabar24/SYS-350/assets/71162295/902a2f12-2e44-4ce6-bc51-169379abbf74)
## Setting up AD w/ Windows Server 2019
- Make a new VM called AD-350
- 2 CPU's, 6-8 GB RAM, Thin Provisioned (under Memory), Set CD to Datastore ISO > SERVER_19_x64_FA23.iso, Network: VM Internal (For Install)
- Normal Bootup and follow Wizard for Install
- Once you get to Admin Password, `Crtl+Shift+F3` to get sysprep window open.
![image](https://github.com/seabar24/SYS-350/assets/71162295/c2bc82bd-6181-4a1f-92b2-971685854252)
- Put that to the side for now, and go within Powershell > `sconfig`
- Download and Install Updates and Pick Recommended:
![image](https://github.com/seabar24/SYS-350/assets/71162295/0a977da5-76df-4877-909f-a4f7441c40df)
- Once updates are done Set Updates to Manual and set time to EST
- Next, run this script for SSH/sysprep in Powershell ISE: https://raw.githubusercontent.com/gmcyber/480share/master/ssh-prep.ps1
- Comment out the last two lines of the script before running.
- This will ask for a deployer password to set. Once that's done, run it again commenting out lines 7-10.
