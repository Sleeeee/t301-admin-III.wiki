## Prerequisites
<details>
<summary>Click to open</summary>

The infrastructure we will start off from is already virtualized inside Proxmox, which means we will first have to understand what it implies before installing Proxmox on our dedicated (virtualized) hypervisor. Here is the infrastructure that has been initialized before this lab : 

<img width="921" height="701" alt="lab01" src="https://github.com/user-attachments/assets/bc23a980-7bca-4b16-8e24-0a246b378da7" />
</details>

## Access the Jump Server

<details>
<summary>Click to open</summary>


The objective of this lab is to configure our firewall and setup Proxmox on a hypervisor. All these actions can be performed from the management LAN `stuMgm`. However, that subnet is not available to the outside, so the solution is to use a jump server that is open to the Internet and is part of the `stuMgm` subnet. To access that jump server, we will use the **Remote Desktop Protocol (RDP)**.

> For Windows users, there is a built-in RDP client called Remote Desktop Connection. Remmina is available on most Linux distributions. Remote Desktop Manager is a solution available for MACOS as well as the other common operating systems.

We can use our dedicated `stu11` user with the default password `Test1234!` on port 33893, as indicated in the lab notes : 

<p align="center">
<img width="860" height="310" alt="20251021_10h16m42s_grim" src="https://github.com/user-attachments/assets/a2600c86-878d-462f-b71e-59b12deb3767" />
</p>

We can now use that gateway to the `stuMgm` LAN. We can then update our password to something more secure and private.

From the jump server, we can reach the hypervisor's management web page at `https://hyp-01.lab.ephec-ti.be` and authenticate using the same credentials.
</details>

## Firewall

<details>
<summary>Click to open</summary>

From `hyp-01`'s interface, we can see that the machines have already been created for us : 

<p align="center">
<img width="237" height="88" alt="20251021_10h36m23s_grim" src="https://github.com/user-attachments/assets/2de3f07f-7d42-4eab-89ac-b54d6fca6a6d" />
</p>

We will first configure the pfSense firewall. To prepare for that, we first need to fetch the MAC addresses and the subnets they are linked to : 

<p align="center">
<img width="471" height="76" alt="20251021_10h35m08s_grim" src="https://github.com/user-attachments/assets/77a9ba7c-f756-4e0a-99e5-a1cb6ec5a9f2" />
</p>

Below is the IP addressing we will be using to configure the firewall : 
- Gateway / DNS server : 172.31.90.254
- WAN (`stuWan`) : 172.31.90.11
- LAN (`stuMgm`) : 172.31.80.211
- OPT2 (`stuVmNet`) : 10.11.0.254

The WAN interface will be obviously used to reach the outside. The LAN interface resides in our management subnet, and the OPT2 interface will act as a default gateway for the VMs we will be virtualizing inside Proxmox, therefore it is placed in the `stuVmNet` network.

In order to install pfSense, we can click on the console tab and follow the installation process. 
</details>