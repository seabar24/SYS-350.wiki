# Milestone 1

## Installing ESXi

Begin by installing USB Thumbstick and RJ45 cable into correct Super on Server Rack.

Then access Super via Browser with assigned Super IP Address.

Login into iKVM to install from USB:

![image](https://github.com/seabar24/SYS-350/assets/71162295/2f43db78-8bc7-42fe-9afa-1acd32c6b77e)

Restart > Spam `F11` key > Select Smaller Drive (500 GB Drive in my case) > Wait for boot to finish.

Set Root Password *REMEMBER THIS*.

Configure Management Network and set Static IPs, Gateways, and DNS.

![image](https://github.com/seabar24/SYS-350/assets/71162295/242be3db-8149-407a-8dbb-5269a94d8875)
![image](https://github.com/seabar24/SYS-350/assets/71162295/573ea05b-9797-4b55-b53b-616011858e9e)
![image](https://github.com/seabar24/SYS-350/assets/71162295/b3792f7b-3e08-42a4-a8a2-5707ce56e1a6)

From there, travel to vSphere using `https://superX.cyber.local`.

![image](https://github.com/seabar24/SYS-350/assets/71162295/9f52a951-d41a-4895-8135-af5084c6dca5)

## Configuring Datastore
