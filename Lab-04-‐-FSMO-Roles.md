Authors : CARMO SILVEIRINHA Tiago, HERTMANS Mathéo, STAS Justin

Date : 23/11/25

## Introduction

<details>
<summary>Click to open</summary>

This fourth lab will be dedicated to managing FSMO roles in our AD domain. FSMO stands for Flexible Single Masters Operation, and aims to resolve conflicts unsolvable by a Multi-Master approach (every DC can write anything to the directory, conflicts are solved in a "last writer wins" approach). When those conflicts become too complex, it is necessary to use a Single Master approach, and FSMO roles are the solution implemented by Windows to decide which DC holds the truth.

Before we start, we will need to deploy a second Domain Controller machine, which will be necessary to swap our FSMO roles over from one DC to the other. Its FQDN will be `DC-02.group11.lab.`. We will simply follow the procedure as described in [Lab 03](https://github.com/Sleeeee/t301-admin-III/wiki/Lab-03-%E2%80%90-Active-Directory). Following the wizard leads us to a working install.

We also need to create a second domain, which we call `child.group11.lab`. We will once again follow the procedure from Lab 03 with the corresponding information.

For more information about the FSMO roles, the [official Microsoft documentation](https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/fsmo-roles) can come in handy.

Before starting the lab, `DC-01` holds all five FSMO roles, as depicted by this output : 

```
> Get-ADDomainController -Identity DC-01 | Select-Object OperationMasterRoles

OperationMasterRoles
--------------------
{SchemaMaster, DomainNamingMaster, PDCEmulator, RIDMaster...}

> Get-ADDomainController -Identity DC-02 | Select-Object OperationMasterRoles

OperationMasterRoles
--------------------
{}
```

After each individual scenario, we will move all roles back to `DC-01` and start the next scenario from this exact configuration.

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

We will turn off the DC that holds the Schema Master role and observe its impact on the forest. Let's first move the Schema Master Role from `DC-01` to `DC-02` : 

```
> Move-ADDirectoryServerOperationMasterRole -Identity DC-02 -OperationMasterRole SchemaMaster

Move Operation Master Role
Do you want to move role 'SchemaMaster' to server 'DC-02.group11.lab' ?
[Y] Yes  [A] Yes to All  [N] No  [L] No to All  [S] Suspend  [?] Help (default is "Y"): y
```

We can also verify that the command was successful : 

```
> Get-ADDomainController -Identity DC-01 | Select-Object OperationMasterRoles

OperationMasterRoles
--------------------
{DomainNamingMaster, PDCEmulator, RIDMaster, InfrastructureMaster}


> Get-ADDomainController -Identity DC-02 | Select-Object OperationMasterRoles

OperationMasterRoles
--------------------
{SchemaMaster}
```

Now let's power off `DC-02`. From `ADSI Edit` on `DC-01`, we will try to modify a schema attribute. In the `ADSI Edit` tool, start by right-clicking the `ADSI Edit` top-level node, and select `Connect to`. Change the Well-known Naming Context to `Schema` and confirm : 

<img width="379" height="387" alt="20260111_20h22m38s_grim" src="https://github.com/user-attachments/assets/1ef89ff2-dc0d-42ab-b242-caa0dfe2aa7a" />

Double click on the new `Schema` node, and then on the `CN=Schema` node. Then we will right click on any existing item, and choose `Properties`. Edit any attribute and click `Apply`. Here is the error we receive : 

<img width="837" height="470" alt="20260111_20h39m59s_grim" src="https://github.com/user-attachments/assets/b56af173-4f85-4f16-b29d-aa957152dc83" />

As expected, due to the absence of a Schema Master, our directory is now unable to process any schema modifications. If we wish these actions to be successful, we will have to power `DC-02` on again.

</details>

## Domain Naming Master
<details>
<summary>Click to open</summary>

### Role

The Domain Naming Master is responsible for creating new domains and deleting orphaned domains, as well as making changes to application directory partitions.

The Domain Naming Master's authority extends to the whole forest.

Without the Domain Naming Master, it is therefore impossible to add/remove domains and application directory partitions.

### Scenario

We will turn off the DC that holds the Domain Naming Master role and observe its impact on the forest. Let's first move the Domain Naming Master Role from `DC-01` to `DC-02` and ensure the role has successfully been transferred as stated in the procedure : 

```
> Move-ADDirectoryServerOperationMasterRole -Identity DC-02 -OperationMasterRole DomainNamingMaster

Move Operation Master Role
Do you want to move role 'DomainNamingMaster' to server 'DC-02.group11.lab' ?
[Y] Yes  [A] Yes to All  [N] No  [L] No to All  [S] Suspend  [?] Help (default is "Y"): y

> Get-ADDomainController -Identity DC-01 | Select-Object OperationMasterRoles

OperationMasterRoles
--------------------
{SchemaMaster, PDCEmulator, RIDMaster, InfrastructureMaster}


> Get-ADDomainController -Identity DC-02 | Select-Object OperationMasterRoles

OperationMasterRoles
--------------------
{DomainNamingMaster}
```

> The original instructions tell us to "add a new domain" via the `Domains and Trusts` tool, but there is no such action as adding a new domain, this has to be done by promoting a Domain Controller to that domain. We will thus use our own method to ensure the Domain Naming Master is off.

Let's power off `DC-02`. To ensure the Domain Naming Master is indeed unreachable, we will open the `Active Directory Domains and Trusts` tool, right click on the top-level `Active Directory Domains and Trusts` node, then click on `Operations Master`. The action will hang for a while, then give a similar output : 

<img width="378" height="276" alt="20260112_05h42m42s_grim" src="https://github.com/user-attachments/assets/e0ec628f-f9aa-48e4-a0b3-04e4d407c65a" />

As we can see, the Domain Naming master cannot be reached, which means any creation/deletion of domains will inevitably fail.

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

We will turn off the DC that holds the Domain Naming Master role and observe its impact on the forest. Let's first move the RID Master Role from `DC-01` to `DC-02` and ensure the role has successfully been transferred as stated in the procedure : 

```
> Move-ADDirectoryServerOperationMasterRole -Identity DC-02 -OperationMasterRole RIDMaster

Move Operation Master Role
Do you want to move role 'RIDMaster' to server 'DC-02.group11.lab' ?
[Y] Yes  [A] Yes to All  [N] No  [L] No to All  [S] Suspend  [?] Help (default is "Y"): y

> Get-ADDomainController -Identity DC-01 | Select-Object OperationMasterRoles

OperationMasterRoles
--------------------
{SchemaMaster, DomainNamingMaster, PDCEmulator, InfrastructureMaster}

> Get-ADDomainController -Identity DC-02 | Select-Object OperationMasterRoles

OperationMasterRoles
--------------------
{RIDMaster}

PS C:\Users\Administrator>

```

Let's power off `DC-02`. We will try and exhaust our RID pool using the `Active Directory Users and Computers` tool. In the main area, right click, then `New > User`. Enter arbitrary data, and follow the wizard until a user is created : 

<img width="436" height="375" alt="20260112_08h32m20s_grim" src="https://github.com/user-attachments/assets/5fbdaf60-7a13-48bc-bc1a-b5293a82124d" />

Repeat the process around 10 times. We fail to receive any error for now. It looks like the pool may be bigger than we anticipated. Reading documentation, we can see that a standard RID batch size granted to a DC is 500. Let's automate this process as it will be way faster than doing this manually. We will write these instructions into a file called `exhaustion.ps1` : 

```
for ($i=1; $i -le 1000; $i++) {
    Try {
        $name = "rid-test-$i"
        New-ADUser -Name $name -OtherAttributes @{'title'="junk"} -ErrorAction Stop
        Write-Host "Created $name" -ForegroundColor Green
    }
    Catch {
        Write-Host "FAILED at user $i" -ForegroundColor Red
        Write-Host $_.Exception.Message -ForegroundColor Yellow
        Break
    }
}
```

> Please note that the original script was generated with Gemini, which we manually modified to fit our use case.

When executing it, we notice that it will not be able to create all 1000 users it was asked for, which means we successfully exhausted the pool, and cannot contact the RID Master for more RIDs !

```
> .\exhaustion.ps1
Created user 1
Created user 2
Created user 3
...
Created user 475
Created user 476
Created user 477
FAILED at user 478
The directory service has exhausted the pool of relative identifiers
```

> It is easy enough to clean up the users from the `Active Directory Users and Computers` GUI tool once the test was done. We can also retry manual user creation and assert that it also fails.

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

We will turn off the DC that holds the PDC Emulator role and observe its impact on the domain. Let's first move the PDC Emulator Role from `DC-01` to `DC-02` and ensure the role has successfully been transferred as stated in the procedure : 

```
> Move-ADDirectoryServerOperationMasterRole -Identity DC-02 -OperationMasterRole PDCEmulator

Move Operation Master Role
Do you want to move role 'PDCEmulator' to server 'DC-02.group11.lab' ?
[Y] Yes  [A] Yes to All  [N] No  [L] No to All  [S] Suspend  [?] Help (default is "Y"): y

> Get-ADDomainController -Identity DC-01 | Select-Object OperationMasterRoles

OperationMasterRoles
--------------------
{SchemaMaster, DomainNamingMaster, RIDMaster, InfrastructureMaster}

> Get-ADDomainController -Identity DC-02 | Select-Object OperationMasterRoles

OperationMasterRoles
--------------------
{PDCEmulator}
```

Let's power off `DC-02`. Again using the `Active Directory Users and Computers` tool, we will select a previously created user, right click and `Reset Password`. Enter any different password and confirm : 

<img width="315" height="148" alt="20260112_09h33m24s_grim" src="https://github.com/user-attachments/assets/eaccf48d-74ac-4636-894b-c3764545f835" />

Let's check if the password has been correctly propagated (we expect the new password to fail, since there is no active PDC Emulator). We will try to login from a client machine `CL-01.group11.lab` : 

<img width="897" height="368" alt="20260112_09h46m16s_grim" src="https://github.com/user-attachments/assets/d3472cd2-78fd-4328-a028-be0d9232ef54" />

Fortunately for the client, and unfortunately for us, the new password that we expected to fail, actually worked. This means we were not able to prove that the PDC Emulator is needed here. This happened because when the client reached for an active Domain Controller, it was only able to reach `DC-01`, which, even though it is not the PDC Emulator, already had the new password locally registered. If we had a third Domain Controller, we could have demonstrated this, but with the current small infrastructure, this is almost guaranteed to always work.

</details>

## Infrastructure Master
<details>
<summary>Click to open</summary>

### Role

The Infrastructure Master is responsible for ensuring cross-domain referential integrity within the forest. It periodically makes sure that foreign objects referenced in its own domain hold the right values. For example, if a user from domain B is member of a group in domain A, the Infrastructure Master for domain A will have to check for any modifications for that user so that cross-domain references are still up to date.

With no active Infrastructure Master in a domain, cross-references will not be maintained up to date, and inconsistencies will start to appear as time passes. The global behavior of the forest will stay the same, as objects will keep their initial SIDs. 

### Scenario

We will turn off the DC that holds the Infrastructure Master role and observe its impact on the forest. Let's first move the Infrastructure Master Role from `DC-01` to `DC-02` and ensure the role has successfully been transferred as stated in the procedure : 

```
> Move-ADDirectoryServerOperationMasterRole -Identity DC-02 -OperationMasterRole InfrastructureMaster

Move Operation Master Role
Do you want to move role 'InfrastructureMaster' to server 'DC-02.group11.lab' ?
[Y] Yes  [A] Yes to All  [N] No  [L] No to All  [S] Suspend  [?] Help (default is "Y"): y

> Get-ADDomainController -Identity DC-01 | Select-Object OperationMasterRoles

OperationMasterRoles
--------------------
{SchemaMaster, DomainNamingMaster, PDCEmulator, RIDMaster}


> Get-ADDomainController -Identity DC-02 | Select-Object OperationMasterRoles

OperationMasterRoles
--------------------
{InfrastructureMaster}
```

Let's power off `DC-02`. To verify if cross-domain integrity is indeed unmanaged, we will add an existing user `patrick` from the domain `laurent.group11.lab` to a group in `group11.lab`. 

> Yes, our subdomain is named `laurent`, this is unconventional yet very efficient. If the domain does not exist, it will be necessary to promote a new Domain Controller within this domain.

As seen below, our group `temp` has two users, `tiago`, which is in `group11.lab`, and `patrick`, from the child domain `laurent.group11.lab` : 

<img width="397" height="453" alt="20260112_13h01m43s_grim" src="https://github.com/user-attachments/assets/b52ac4a5-4159-4248-a3b0-b99b6b81a16e" />

We will rename `tiago` to `tiago_temp` to ensure same-domain references are still maintained. After renaming the user, the group successfully changed the name : 

<img width="399" height="454" alt="20260112_13h04m00s_grim" src="https://github.com/user-attachments/assets/f8871952-af89-448d-8466-5857ee25d291" />

Let's now rename `patrick` to `patrick_temp` from the Domain Controller in the child domain. When we come back to the group members overview, we notice that the name has been modified, unlike we expected. This happened because `DC-01` is a Global Catalog, which means it holds a copy of each object within the forest. Unlucky for us, again : 

<img width="399" height="454" alt="20260112_13h04m00s_grim" src="https://github.com/user-attachments/assets/f11c5f11-12eb-4ba9-b400-dd150b172b40" />

</details>