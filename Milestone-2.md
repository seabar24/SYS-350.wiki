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

## vCenter

Go within Wired Connections of mgmt1 and change DNS Sever and Search Domains to the AD-350 DNS Server and Domain.

![image](https://github.com/seabar24/SYS-350/assets/71162295/9d43dccf-d8f5-4003-8551-2d9b400afefe)

After that, add DNS Records for both `vcenter` (10.0.17.3) and `ESXi` (192.168.7.11). Make a new Zone for ESXi IP address in PTR Records.

![image](https://github.com/seabar24/SYS-350/assets/71162295/ea708d2f-2fed-4fa2-8e48-57a24bd7344c)

![image](https://github.com/seabar24/SYS-350/assets/71162295/f548ddff-ff84-46fd-b458-11b9943f2933)

Once network configuration is done, go within mgmt1 VM Settings and Mount `VMware-VCSA-all-8.0.0-20519528.iso` from Datastore 2.

![image](https://github.com/seabar24/SYS-350/assets/71162295/84372cee-2499-4a73-9e6d-60b9884631ff)

**Once it's Mounted, go within the mgmt1 terminal and navigate to 'VMWare VCSA' > vcsa-ui-installer > lin64. Then run the installer with `./installer`.** (I was a goober and this confused me for awhile till I saw the video explain it).

### Installer
- Go to Install
- Deploy vCenter Server
- Accept End User License Agreement
- Set ESXi host or vCenter Server name to `superx.yourname.local`
- Login in using ESXi Credentials
- Answer `Yes` to Cert Warning
- VM name: `vcenter`
- Set your own root password. **REMEMBER THIS FOR LATER**
- `Small` Deployment Size and Default Storage size
- Datastore 2 and Enable Thin Disk Mode

Network Settings:

![image](https://github.com/seabar24/SYS-350/assets/71162295/cfa0ddb1-b980-48c8-be3a-ee1e848695c1)

### Installer Stage 2
- I chose to Synchronize time with the ESXi host, though you may want to choose NTP Server and set it as `pool.ntp.org`.
- SSO domain name: `vsphere.local` and set Credentials for Password. **REMEMBER THIS.**
- Uncheck 'Join the VMware's Customer Experience Improvement Program'
- Finish

vsphere client: `https://vcenter.yourname.local`
vCenter Server Management: `https://vcenter.yourname.local:5480`

### Updating vCenter
Head to vCenter Server Management. Go to Update > Available Updates > Select `8.0.1.00300` for Stage and Install.

- Accept End User's License Agreement
- Uncheck 'Join CEIP'
- Select 'I have backed up vCenter Server and its associated databases.' (If it fails, we can always reinstall).