Authors : CARMO SILVEIRINHA Tiago - HERTMANS Mathéo - STAS Justin

Date : 10/11/2025

## Introduction

<details>
<summary>Click to open</summary>
In this third lab, we will begin to explore services related to Active Directory.

</details>

## Prerequisites

<details>
<summary>Click to open</summary>
Before starting Lab 3, we need to set up storage space for large ISO files. In Lab 2, we configured storage using ZFS and LVM as part of setting up our Proxmox cluster. For Lab 3, we need to clear the storage space previously created on your hypervisors and remove any ZFS storage configurations on those disks in order to reclaim disk space. Next, we need to create a new directory-based storage area: first by creating a directory on the hypervisor itself, then by creating a storage directory at the data centre level in Proxmox, ensuring that the ‘ISO Image’ content is enabled. This configuration will provide a clean storage location for the Windows Server ISOs required in Lab 3.


</details>


## Windows Server Installation

<details>
<summary>Click to open</summary>
Two virtual machines were created using Windows Server 2025 ISO. One virtual machine was configured as a domain controller, while the other served as a client workstation. Each virtual machine was placed in different subnets to ensure proper network segmentation. The virtual disks allocated to both machines have 50 GB each to optimise disk usage. The Virtio drivers were connected via ISO, as Windows Server does not natively recognise this hardware.

* For the storage: ```D:\vioscsi\win11\amd64```

* For the network : ```D:\NetKVM\w11\amd64```

</details>

## Domain configuration

<details>
<summary>Click to open</summary>
The Domain Controller (Windows machine) is configured with the name WIN-CONTROLLER, the right time zone, and a static IP address in the server subnet.

<p align="center">
<img width="1450" height="476" alt="image" src="https://github.com/user-attachments/assets/1e36ff4d-0d4d-45a5-9c06-e9fef6f148c1" />
</p>

Required roles were installed: Active Directory Domain Services (AD DS), DNS, DHCP, and File Sharing.

The server was promoted to a domain controller for a new domain in the group11.lab TLD.

<p align="center">
<img width="895" height="648" alt="image" src="https://github.com/user-attachments/assets/f1f3e132-0982-4a5f-a146-fc79ae16cff5" />
</p>

After the mandatory reboot, the installation was validated using dcdiag and dcdiag /test:DNS in Command Prompt.

<p align="center" float="left">
<img width="400" alt="image" src="https://github.com/user-attachments/assets/38162f3d-3636-4306-8c8d-0da54714bf03" />
<img width="400" alt="image" src="https://github.com/user-attachments/assets/9037abce-165b-4ce6-960b-0b32357a7449" />
</p>

</details>

## Managing AD with the ADUC Console
<details>
<summary>Click to open</summary>
Using the Active Directory Users and Computers (ADUC) utility, we created three organisational units (OUs) (computers11, groups, and users11).

<p align="center">
<img width="232" height="586" alt="image" src="https://github.com/user-attachments/assets/d102bbc9-d0aa-4b28-87a5-6abe79b54070" />
</p>

A personal account was created inside the users11 organisational units.

<p align="center">
<img width="742" height="71" alt="image" src="https://github.com/user-attachments/assets/596317a6-c827-4b8f-b6ef-0a60ff5bbb0a" />
</p>

A students group was created in the groups OU, and the new user was added to this group.


For the client workstation, we configured the AD server as its DNS server. Afterwards, we joined the client machine to the domain we had just created. Its computer account appeared in ADUC, and we moved it to the computers OU to keep things organized. Finally, we successfully logged into the client machine with the new user account, confirming that domain authentication worked as expected.

</details>

</details>

## Domain Policy Management 
<details>
<summary>Click to open</summary>
A domain-wide Network Time Protocol (NTP) configuration has been applied via Group Policy objects to ensure consistent time synchronisation across all computers in the domain. The NTP client settings specify a designated NTP server (10.11.0.50).

<p align="center">
<img width="800" height="744" alt="image" src="https://github.com/user-attachments/assets/c1f129af-1221-4991-9788-6f3b47a40162" />
<img width="1499" height="941" alt="image" src="https://github.com/user-attachments/assets/f7514579-eb12-4b4f-9b24-58c684df9f32" />
</p>

A password complexity policy has been configured and applied to all users in the domain. This policy requires passwords to have a minimum length (8 characters), enforces password history (24 previous passwords stored), applies complexity requirements (including letters, numbers, and symbols), and sets a maximum validity period for passwords. These measures help improve domain security by reducing the risk of weak or easily guessed passwords.

<p align="center">
<img width="926" height="670" alt="image" src="https://github.com/user-attachments/assets/0b1081aa-6eaa-4ff9-a620-7cdbbc6a98f2" />
</p>

Remote Desktop (RDP) access was permitted for all members of the "students" group using group policies. The relevant policy was enabled, allowing users in GROUP11\students to connect via Remote Desktop Services to domain computers. This configuration is managed from the Group Policy Management Editor, where group membership and access rights are clearly defined.

<p align="center">
<img width="925" height="634" alt="image" src="https://github.com/user-attachments/assets/c55d0a51-ee93-4982-89fe-b132a005f079" />
<img width="1497" height="940" alt="image" src="https://github.com/user-attachments/assets/8a83576c-9f8d-451b-95cb-de2cbf01ef73" />
</p>

</details>

