Authors : CARMO SILVEIRINHA Tiago, HERTMANS Mathéo, STAS Justin

Date : 23/11/25

## Introduction

<details>
<summary>Click to open</summary>

This fourth lab will be dedicated to managing FSMO roles in our AD domain. Before we start, we will need to deploy a second Domain Controller machine, which will be necessary to swap our FSMO roles over from one DC to the other. We will simply follow the procedure as described in [Lab 03](https://github.com/Sleeeee/t301-admin-III/wiki/Lab-03-%E2%80%90-Active-Directory). Following the wizard leads us to a working install.

We also need to create a second domain, which we call `stu11.lab`. We will once again follow the procedure from Lab 03 with the corresponding information.

For more information about the FSMO roles, the [official Microsoft documentation](https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/fsmo-roles) can come in handy.
</details>

## Switch any FSMO role between Domain Controllers
<details>
<summary>Click to open</summary>
</details>

## Schema Master
<details>
<summary>Click to open</summary>

### Role

The Schema Master's responsibility is to perform all the modifications to the directory schema, so anything that relates to the structure of the LDAP units. It is able to manipulate object classes (User, Computer, Group, ...), attributes (e.g. add a "LinkedIn account" field for Users), and any structural relation between objects.

The Schema Master's authority extends to the whole forest.

The absence of a Schema Master in the forest would not break the global functioning of daily operations, but any structural modification regarding the LDAP schema would fail.

### Scenario

We will turn off the DC that holds the Schema Master role and observe its impact on the forest.

</details>

## Domain Naming Master
<details>
<summary>Click to open</summary>

### Role

The Domain Naming Master is responsible for creating new domains and deleting orphaned domains, as well as making changes to application directory partitions.

The Domain Naming Master's authority extends to the whole forest.

Without the Domain Naming Master, it is therefore impossible to add/remove domains and application directory partitions.

### Scenario

We will turn off the DC that holds the Domain Naming Master role and observe its impact on the forest.

</details>

## RID Master
<details>
<summary>Click to open</summary>

### Role

The RID is the Relative Identifier of a user (e.g. 1003), forming the last part of the Security Identifier (SID) (e.g. S-1-5-21-3623811015-3361044348-30300820-1003). The RID is unique throughout an AD domain, with RIDs < 1000 reserved for built-in system accounts, and RIDs <= 1000 available for regular user accounts.

The RID Master is responsible for allocating RID Pools to the Domain Controllers in its domain. Each DC will therefore be given a certain amount of RIDs to allocate when needed. When creating a new object, the DC attaches the unique SID to it, containing one of the RIDs it "owns". When a DC starts lacking RIDs (when it falls under a certain threshold), it sends a request to the RID Master, which will grant it new unused RIDs.

The RID Master's authority extends to its domain.

A domain with no RID Master will eventually be unable to create new objects because it lacks the ability to allocate new RIDs.

### Scenario

We will turn off the DC that holds the Domain Naming Master role and observe its impact on the forest.

</details>

## PDC Emulator
<details>
<summary>Click to open</summary>

### Role

The Primary Domain Controller (PDC) Emulator is responsible for many tasks within a domain : 
- Time synchronization
- Password changes (will mirror changes to other Domain Controllers)
- Account lockout processing
- Preferred DC for certain high-privilege tasks

The PDC Emulator's authority extends to its domain. The PDC Emulator at the root of the forest is the time source for the whole forest, and is thus expected to fetch the time from an external source.

When the PDC Emulator cannot be reached, it will most importantly be impossible to reflect password changes to the whole domain. If the PDC Emulator is offline for too long, the clock skew may become too large to even perform Kerberos authentication (5 minutes default).

### Scenario

We will turn off the DC that holds the PDC Emulator role and observe its impact on the forest.

</details>

## Infrastructure Master
<details>
<summary>Click to open</summary>

### Role



### Scenario

</details>