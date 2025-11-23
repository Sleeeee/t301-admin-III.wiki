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

For the storage: ```D:\vioscsi\win11\amd64```

For the network : ```D:\NetKVM\w11\amd64```

</details>