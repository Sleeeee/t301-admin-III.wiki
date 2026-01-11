Authors : CARMO SILVEIRINHA Tiago, HERTMANS Mathéo, STAS Justin

Date : 23/11/25

## Introduction

<details>
<summary>Click to open</summary>

This fourth lab will be dedicated to managing FSMO roles in our AD domain. FSMO stands for Flexible Single Masters Operation, and aims to resolve conflicts unsolvable by a Multi-Master approach (every DC can write anything to the directory, conflicts are solved in a "last writer wins" approach). When those conflicts become too complex, it is necessary to use a Single Master approach, and FSMO roles are the solution implemented by Windows to decide which DC holds the truth.

Before we start, we will need to deploy a second Domain Controller machine, which will be necessary to swap our FSMO roles over from one DC to the other. We will simply follow the procedure as described in [Lab 03](https://github.com/Sleeeee/t301-admin-III/wiki/Lab-03-%E2%80%90-Active-Directory). Following the wizard leads us to a working install.

We also need to create a second domain, which we call `stu11.lab`. We will once again follow the procedure from Lab 03 with the corresponding information.

For more information about the FSMO roles, the [official Microsoft documentation](https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/fsmo-roles) can come in handy.
</details>

## Transfer any FSMO role between Domain Controllers
<details>
<summary>Click to open</summary>

In order to transfer an FSMO role to another Domain Controller, we need to log into any DC that has sufficient permissions regarding the FSMO role scope (for example, you will need to be a member of Schema Admins to transfer the Schema Master role).

Start a PowerShell session and enter this command :

```
Move-ADDirectoryServerOperationMasterRole -Identity <NewRoleHolder> -OperationMasterRole <RoleName,[RoleName,...]>
```

> If the command throws an error, it may be possible to bypass it with the `-Force` flag.

Once prompted to confirm, enter `[Y]`

To ensure the FSMO role has successfully been transferred, we can run this command to display the roles held by that specific DC : 

```
Get-ADDomainController -Identity <TargetDC> | Select-Object OperationMasterRoles
```

If the output contains the FSMO role we are looking for, this means the operation was successful !

</details>

## Schema Master
<details>
<summary>Click to open</summary>

### Role

The Schema Master is responsible for performing all the modifications impacting the directory schema, so anything that relates to the structure of the LDAP units and their interactions. It is able to manipulate object classes (User, Computer, Group, ...), attributes (e.g. add a "LinkedIn account" field for Users), and any structural relation between objects.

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

We will turn off the DC that holds the PDC Emulator role and observe its impact on the domain.

</details>

## Infrastructure Master
<details>
<summary>Click to open</summary>

### Role

The Infrastructure Master is responsible for ensuring cross-domain referential integrity within the forest. It periodically makes sure that foreign objects referenced in its own domain hold the right values. For example, if a user from domain B is member of a group in domain A, the Infrastructure Master for domain A will have to check for any modifications for that user so that cross-domain references are still up to date.

With no active Infrastructure Master in a domain, cross-references will not be maintained up to date, and inconsistencies will start to appear as time passes. The global behavior of the forest will stay the same, as objects will keep their initial SIDs. 

### Scenario

We will turn off the DC that holds the Infrastructure Master role and observe its impact on the forest.

</details>