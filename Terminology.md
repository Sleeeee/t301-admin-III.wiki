This page is dedicated to explaining some of the terms that may be ambiguous or that have not been explained through the labs.

## Hardware (virtualized)

- iSCSI : Protocol for enabling high-speed storage communication over an Ethernet network. Computers use iSCSI adapters to manipulate block-level data.
- Storage Area Network (SAN) : Local network which contains shared blocks of data. In a virtualization context, it is incredibly useful for migrations, because control over a set of data can be easily transferred from one hypervisor to the other, without having to relocate the actual disk storage.

## Software

- Logical Volume Manager (LVM) : Linux-based interface between hardware disks and file systems, allowing to map out multiple partitions of different types within the same disk, enable RAID, and much more. It abstracts physical storage into a pool (Volume Group) which makes it easier to manage large fleets of hard drives.
- Linux Bridge : Virtual switch that can aggregate multiple "physical" ports. It allows multiplexing for its slave interfaces to share a single uplink. Linux Bridges can be VLAN-aware and allow internal sub-network isolation (VLANs).

## Active Directory

- Domain : This is a large logical unit that acts as an administrative and security boundary in Active Directory. It contains its own users, computers, groups, policies.
- Forest : This is the largest scope in a enterprise configuration, which contains all the domains (if there are more than one). The AD forest spans over the company as a whole.
- Realm : This term defines the authentication boundary and is usually used in a Kerberos context. A domain maps out one-to-one with a realm.

## SNMP / LibreNMS

- Management Information Base (MIB) : Dictionary that maps out information types to Object IDs (OID), for example `1.3.6.1.2.1.1.3.0` for System Uptime.