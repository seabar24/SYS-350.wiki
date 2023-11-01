# Pre-Install
## Basic Setup

Using the USB Installer ([RUFUS](https://rufus.ie/en/)) and a USB Thumbstick, installed the `xubuntu-22.04` Desktop ISO from one of the two iso sites:

* 192.168.7.240/isos 

OR
* 192.168.7.241/isos

On the installer it will look something like this:

![image](https://github.com/seabar24/SYS-350/assets/71162295/16e4ee7f-21dd-409b-8da5-4cd44daf6220)

Make sure to set the `Device` and `Boot Selection` to the Thumbstick and ISO file. Keep the default settings except for `Cluster Size` which should be set to 16kb block size.

Start the install which should only take a minute or two.

## Installing xubuntu on Super

Get IPMI Password from Super sticker as well as IPMI IP Address assigned to your super.

Connect thumbstick with `xubuntu-22.04` Desktop installed to your Super. 

From there connect to your Super via your IPMI, signing in with the password from your super.

![image](https://github.com/seabar24/SYS-350/assets/71162295/b8eba6a0-7e90-4559-9b9e-fbb4872630f5)

From here, go to `Remote Control` > `iKVM/HTML5` and connect to your Super.

### Setting up xubuntu on Super

Reboot super and spam `f11` to get to boot menu

* Boot from UDISK(USB)
* Install Ubuntu **(DO NOT UPGRADE UBUNTU)**
* Let DHCP Server handle network assignment. Else, set the network configuration yourself.

# Openstack 
## Commands for Openstack Install
`sudo snap install microstack --devmode --beta`
* Installs microstack, a smaller version of Openstack, from the beta channel.
* Wait for installation process to be complete. 

You should get a message like this to know if it's correctly installed:

`microstack (beta) ussuri from Canonical✓ installed`

Once installed successfully, run this command to have Microstack be initialized for networks and databases to be configured:

`sudo microstack init --auto --control`

Initialization should take between 15-20 minutes to complete

## Accessing Openstack

Go within your xubuntu Desktop terminal enter:

`sudo snap get microstack config.credentials.keystone-password`

This will give you the password for the `admin` account on your Openstack site. 

Visit https://10.20.20.1 and enter your credentials into the log in.

## Openstack Instances

You can create instances with Openstack using Linux Distro CirrOS, which was added during the building of your Openstack.

Launch your xubuntu Desktop terminal and run this command to create an instance:

`microstack launch cirros --name test`

* Replace `test` with whatever you want to name your instance

The output should give you a message telling you how to ssh into your instance. Something similar to this:

`Access it with 'ssh -i /home/ubuntu/snap/microstack/common/.ssh/id_microstack cirros@10.20.20.123'`

The IP Address may not be the same, but it'll tell you how to access your instance. Use your normal credentials when prompted.

* In case your credentials don't work, the default cirros password is: “gocubsgo”

You can then check `uptime` to see that Linux commands work within it. As well as checking the Openstack Instances tab will show your Instance created.