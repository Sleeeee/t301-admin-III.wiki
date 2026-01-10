Authors : CARMO SILVEIRINHA Tiago, HERTMANS Mathéo, STAS Justin

Date : 23/11/25

## Introduction

<details>
<summary>Click to open</summary>

This fourth lab will be dedicated to managing FSMO roles in our AD domain. Before we start, we will need to deploy a second Domain Controller machine, which will be necessary to swap our FSMO roles over from one DC to the other. We will simply follow the procedure as described in [Lab 03](https://github.com/Sleeeee/t301-admin-III/wiki/Lab-03-%E2%80%90-Active-Directory). Following the wizard leads us to a working install.

We also need to create a second domain, which we call `stu11.lab`. We will once again follow the procedure from Lab 03 with the corresponding information.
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

The absence of a Schema Master in the forest would not break the global functioning of daily operations, but any structural modification regarding the LDAP schema would fail.

### Scenario

We will disable the Schema Master and observe its impact on the forest.

</details>

## Domain Naming Master
<details>
<summary>Click to open</summary>
</details>

## RID Master
<details>
<summary>Click to open</summary>
</details>

## PDC Emulator
<details>
<summary>Click to open</summary>
</details>

## Infrastructure Master
<details>
<summary>Click to open</summary>
</details>

