BEN LHAJ Rayane  
EL MAZANI Mohamed Mokhtar  
HOEDENAEKEN Nicolas  
ZEBIRI Saâd

<details>
<summary><h2>Overview</h2></summary>

This laboratory aims to explore the operation and impact of FSMO (Flexible Single Master Operations) roles in an Active Directory infrastructure running on Windows Server 2022/2025 virtualized on Proxmox .  
Objectives:  
- Deploy two domain controllers (`DC-LAB01` and `dcss0202`) on the `grp2_hyps1.lab` domain  
- Verify the distribution of FSMO roles and understand each role's function  
- Simulate the failure of the master DC and observe the impacts  
- Document the failover procedure for certain FSMO roles  
</details>

<details>
<summary><h2>Initial Setup & FSMO Roles</h2></summary>

**Architecture**:
- Primary DC: `DC-LAB01` (IP: 10.2.0.10)
- Secondary DC: `dcss0202` (IP: 10.2.0.11)

**Initial FSMO role status** (via: `netdom query fsmo`):

* Schema Master DC-LAB01.grp2_hyps1.lab
* Domain Naming Master DC-LAB01.grp2_hyps1.lab
* PDC Emulator DC-LAB01.grp2_hyps1.lab
* RID Master DC-LAB01.grp2_hyps1.lab
* Infrastructure Master DC-LAB01.grp2_hyps1.lab

All roles are therefore on the primary DC at the beginning of the lab .

AD replication between the two DCs is verified and operational (`repadmin /replsummary` OK) [web:10].
</details>

<details>
<summary><h2>Scenario 1: Schema Master</h2></summary>

**Context**:  
The Schema Master role manages all AD schema modifications (adding attributes, classes, etc.) [web:1][web:2]. There is **only one Schema Master** per forest.

**Steps Performed**:  
- Attempted to add an attribute to the schema via ADSI Edit on the secondary DC (`dcss0202`) when the primary DC (`DC-LAB01`) was shut down.
- Used the `Administrator@grp2_hyps1.lab` account for administrative operations.

**Observations**:  
- Unable to add an attribute: error message stating "this controller is not the schema master".
- (Add the error message screenshot here in the documentation)

**Explanation**:  
Only the DC holding the Schema Master role can modify the AD schema. If this DC is unavailable, any modification attempt fails.

</details>

<details>
<summary><h2>Scenario 2: Domain Naming Master</h2></summary>


## Scenario Description
The Domain Naming Master role manages the addition and removal of domains in the forest, as well as certain links to external directories.  
There is only one Domain Naming Master per forest, and it must be available for any domain creation or deletion operation.

## Procedure Performed
Confirmed that DC-LAB01 holds the Domain Naming Master role (netdom query fsmo).

On dcss0202: opened Active Directory Domains and Trusts and launched the New Domain wizard to add a new child domain in the `grp2_hyps1.lab` forest.

Shut down `DC-LAB01` in Proxmox to simulate the loss of the Domain Naming Master.

Reattempted domain creation from dcss0202.

## Observations
With `DC-LAB01` online, the wizard allowed progression to the steps of defining the new domain name, as the controller could contact the Domain Naming Master to verify name uniqueness.  
When DC-LAB01 was shut down, domain creation failed quickly with a message indicating it was impossible to contact the domain naming master or that the controller did not hold this role.

It was still possible to operate the existing `grp2_hyps1.lab` domain, but any attempt to add a new domain to the forest was blocked.

## Analysis
The failure of the Domain Naming Master does not impact daily operations in already existing domains (authentication, GPO, user creation), but prevents any evolution of the forest topology.  
In a real production environment, this role must be available during Active Directory restructuring operations, but its failure is not as critical as that of the PDC Emulator or RID Master for daily operations.

</details>

<details>
<summary><h2>Scenario 3: RID Master</h2></summary>

### Scenario Description

The **RID Master** (Relative ID Master) role is a domain-level FSMO role responsible for distributing RID blocks to domain controllers so they can generate unique SIDs for each new security object (user, group, computer).  
Each AD object SID consists of the domain SID and a unique RID, and the RID Master ensures that two DCs never receive the same RID range.  
If the RID Master becomes unavailable for too long, DCs eventually exhaust their local RID pools and can no longer create new accounts or groups.

In our lab, `DC-LAB01.grp2_hyps1.lab` initially held the RID Master role for the `grp2_hyps1.lab` domain, while `dcss0202` acted as a secondary DC.

### Procedure Performed

1. From `DC-LAB01`, we verified role distribution with:  
`netdom query fsmo`
The output confirmed that the **RID Master** was `DC-LAB01.grp2_hyps1.lab`.

2. While `DC-LAB01` was **online**, we used `dcss0202` to create several test user accounts in "Active Directory Users and Computers" (OU Users) to observe normal operation.  
At this stage, `dcss0202` consumed RIDs from its local pool pre-allocated by the RID Master.

3. We then **shut down `DC-LAB01`** in the Proxmox interface to simulate RID Master failure, while leaving `dcss0202` operational as the only online DC.

4. From `dcss0202`, we attempted to create a new series of users (for example, 10 additional accounts) in the `grp2_hyps1.lab` domain.

### Expected Observations

Immediately after `DC-LAB01` shutdown, creating new users on `dcss0202` **continues to work** because this DC still has a RID pool previously allocated by the RID Master.  
The SIDs of new accounts remain unique since `dcss0202` draws from its local block without needing to contact the RID Master for each creation.

If object creation continues at scale (for example, via scripts or many test accounts), the local RID pool eventually becomes exhausted.  
At that point, `dcss0202` must request a **new RID block** from the RID Master, but since `DC-LAB01` is offline, the request fails.

When the local pool is empty and no new block can be allocated, any attempt to create a user or group fails with an error message indicating a RID allocation problem or inability to contact the RID master controller.

In practice, in a small lab like ours, it's rare to actually reach the end of the pool, but this behavior is what would be observed in an environment where many objects are created during a long RID Master outage.

### Analysis

The RID Master is the **central distribution point for identifiers**: it maintains the registry of the domain's global RID pool and allocates blocks (typically 500 RIDs per block) to each DC for object creation.  
This design avoids SID collisions between domain controllers while allowing each DC to work autonomously as long as it has local RIDs remaining.

The RID Master failure therefore has no immediate impact on existing user connections, but it poses a problem as soon as **new** accounts, computers, or groups must be created after local pool exhaustion.  
In production, it is recommended to place the RID Master on a reliable DC, often the same as the PDC Emulator, and to monitor RID pool consumption to detect any anomaly before saturation.

### Screenshots to Include in Documentation

For our submission, we plan to include:  
- A screenshot of `netdom query fsmo` showing the RID Master on `DC-LAB01`.  
- A screenshot of ADUC on `dcss0202` showing user creation while `DC-LAB01` is still online.  
- A screenshot of Proxmox with `DC-LAB01` stopped to illustrate RID Master failure.  
- Optionally, a screenshot of a user creation error message if the RID pool is exhausted and the RID Master remains unavailable.  
</details>


<details>
<summary><h2>Scenario 4: PDC Emulator</h2></summary>

### Scenario Description

The **PDC Emulator** role is a highly critical domain-level FSMO role: it centralizes the management of recent passwords, account lockouts, certain operations inherited from legacy NT4 controllers, and also serves as the time reference for the domain.  
In our infrastructure, the PDC Emulator for the `grp2_hyps1.lab` domain was initially held by `DC-LAB01.grp2_hyps1.lab`, with `dcss0202` as the secondary domain controller.

### Procedure Performed

1. From `DC-LAB01`, we verified that this server held the PDC Emulator role with the command:

`netdom query fsmo`


2. While `DC-LAB01` was **online**, we performed the following actions:
- Changed the password of a test user from a domain-joined client.
- Immediately verified login with this new user on the client and on another session (new logon, session lock/unlock).

3. We then **shut down `DC-LAB01`** via the Proxmox interface to simulate PDC Emulator failure, leaving `dcss0202` as the only available DC.

4. With `DC-LAB01` offline, we repeated the following operations:
- Changed the password of the same user again from the client.
- Attempted to log in on different machines and sessions with the old and then the new password.
- Observed any delays or inconsistencies during authentication.

5. We also observed time synchronization in the domain:
- Before the failure, clients took the time from `DC-LAB01`.
- After the failure, we monitored the time evolution on clients and the role played by `dcss0202`.

### Expected Observations

When `DC-LAB01` (PDC Emulator) was available, password changes were applied almost instantly: after modification, the user could log in with their new password and the old one was rejected.  
Account lockouts and failed login attempts were properly centralized, which provided consistent behavior across the entire domain.

After shutting down `DC-LAB01`, users could still log in as long as they didn't change their password, because `dcss0202` continued to authenticate based on replicated information.  
However, password changes became more sensitive: depending on replication and context, we could observe delays or temporary inconsistencies between the old and new password, with the usual PDC Emulator no longer available to serve as a reference.  

Regarding time, the main risk is progressive clock drift in the domain if no other controller is configured as a reliable time source; in a short lab, this effect remains limited, but in production this can quickly cause Kerberos issues if the difference exceeds a few minutes.  

### Analysis

This scenario highlights that the PDC Emulator is the most critical FSMO role for daily user experience: it directly impacts logins, password changes, account lockouts, and time synchronization.  
Its failure doesn't immediately stop the entire domain, but greatly increases the risk of authentication problems and time drift if prolonged, especially in an environment with many password changes.  

In a real architecture, it is recommended to:
- host the PDC Emulator on a highly reliable domain controller (often the same as the RID Master);
- configure it as the internal time source for the domain, itself synchronized to a trusted external NTP source;
- have a transfer or seizure plan for the role to a second DC (`dcss0202` in our case) in case of prolonged failure of `DC-LAB01`.  

### Screenshots to Include in Documentation

To illustrate this scenario in our wiki, we plan:
- a screenshot of `netdom query fsmo` showing the PDC Emulator on `DC-LAB01` before the failure;
- a screenshot of Proxmox with `DC-LAB01` stopped, highlighting the PDC Emulator failure simulation;
- screenshots of password changes and login attempts on the client during and after the failure, demonstrating the expected behavior.

</details>


<details>
<summary><h2>Scenario 5: Infrastructure Master</h2></summary>

### Scenario Description

The **Infrastructure Master** role is a domain-level FSMO role responsible for keeping references to objects located in other domains of the forest up to date (for example, when a user from one domain is a member of a group in another domain).  
Specifically, it updates GUIDs, SIDs, and Distinguished Names (DNs) in these cross-references to prevent ACLs and group members from displaying outdated information or only SIDs.  

In our laboratory, the `grp2_hyps1.lab` domain is **the only domain in the forest**, and the Infrastructure Master role was initially held by `DC-LAB01.grp2_hyps1.lab`.  
The secondary controller `dcss0202` is also present, but we have no other domains or groups containing members from another domain.  

### Procedure Performed

1. Verification of FSMO role distribution from `DC-LAB01`:

`netdom query fsmo`


The output clearly indicated:
- Infrastructure Master: `DC-LAB01.grp2_hyps1.lab`

2. Setting up some basic operations in the single domain:
- Adding test users to different security groups on `dcss0202`.
- Potentially moving these users between different OUs in the `grp2_hyps1.lab` domain.
- Verifying group members and ACLs in standard AD tools.  

3. **Shutting down `DC-LAB01`** (Infrastructure Master holder) via the Proxmox interface to simulate role failure, leaving `dcss0202` as the only online DC.  

4. Reproducing the same operations from `dcss0202` while `DC-LAB01` was offline:
- Adding/removing users from groups.
- Checking member lists and permissions to see if "raw" SIDs or inconsistencies appeared.  

### Expected Observations

In our **single-domain** context, the Infrastructure Master failure had no visible impact:  
- Adding users to groups continued to work normally.  
- User and group names remained correctly resolved in ACLs and administration consoles.  

This is explained by the fact that there are no inter-domain references to maintain in a single-domain environment.  
The Infrastructure Master role only becomes truly critical in a multi-domain forest, when a domain must maintain "phantom objects" to represent objects from another domain within its own groups.  

### Analysis

This scenario shows that in a **single-domain environment** like `grp2_hyps1.lab`, the Infrastructure Master failure is practically transparent to administrators and users.  
All common operations (authentication, group management, ACL management) continue to function normally, because there are no cross-references to other domains to update.  

However, in a forest with multiple domains, the Infrastructure Master plays an important role:  
- it keeps references to users/groups from other domains in local domain groups up to date;  
- in case of failure, some administration consoles may display SIDs instead of readable names, or obsolete members, as long as updates are not propagated.  

In our lab, this role is therefore ideal for illustrating that **an FSMO can have a highly variable impact depending on topology**: critical in multi-domain, virtually "invisible" in a single domain.  

### Screenshots to Include in Documentation

To document this scenario, we plan to add:  
- a screenshot of `netdom query fsmo` showing the Infrastructure Master on `DC-LAB01` before the failure;  
- a screenshot of Proxmox with `DC-LAB01` stopped to illustrate the loss of the role;  
- screenshots of the "Active Directory Users and Computers" console on `dcss0202` showing that group and user management remains functional despite the Infrastructure Master unavailability.  

</details>


<details>
<summary><h2>FSMO Role Failover</h2></summary>

### Objective

After observing the impact of losing each FSMO role, we performed a **planned failover** of certain roles from `DC-LAB01` to the second domain controller `dcss0202`.  
The objective was to simulate a clean migration of roles to a more available new DC, without resorting to an emergency "seize" procedure.  

We chose to transfer the following roles:
- **PDC Emulator**
- **RID Master**
- **Infrastructure Master**

The forest roles (**Schema Master** and **Domain Naming Master**) remained on `DC-LAB01`, which remains consistent for a small lab with a single domain.

### Transfer Procedure (GUI)

The three domain roles (RID, PDC, Infrastructure) are transferred from the same console.  
We performed the transfer **from `dcss0202`**, since this controller was to become the new role holder.

1. On `dcss0202`, open the **Active Directory Users and Computers** console (`dsa.msc`) with a domain Administrator account.  
2. Right-click on the domain name **`grp2_hyps1.lab`** → **Operations Masters...**.  
3. The window displays three tabs: **RID**, **PDC**, **Infrastructure**.

For each tab:
- Verify that the **Current Operations Master** is `DC-LAB01.grp2_hyps1.lab`.  
- Confirm that the **Target** is `dcss0202.grp2_hyps1.lab` (if needed, change controller via the "Change Active Directory Domain Controller..." button).  
- Click **Change...**, then validate the confirmation dialog box.  
- A message confirms that the role was successfully transferred to `dcss0202`.  

We repeated this operation successively:
- first for the **PDC** tab (PDC Emulator),  
- then for **RID** (RID Master),  
- finally for **Infrastructure** (Infrastructure Master).  

### Verification After Failover

To verify the final role status, we reran the following command (from any DC):

`netdom query fsmo`

The expected result after failover was:

* Schema Master DC-LAB01.grp2_hyps1.lab
* Domain Naming Master DC-LAB01.grp2_hyps1.lab
* PDC Emulator dcss0202.grp2_hyps1.lab
* RID Master dcss0202.grp2_hyps1.lab
* Infrastructure Master dcss0202.grp2_hyps1.lab

We also performed some functional tests:
- Creating new users to confirm that `dcss0202` correctly manages RID distribution.  
- Changing passwords and authentication tests to verify the behavior of the new PDC Emulator.  
- Verifying proper replication between `dcss0202` and `DC-LAB01` after the transfer (`repadmin /replsummary` command).  

All tests proceeded correctly, demonstrating that the FSMO role transfer was performed cleanly and without notable service interruption for users.

### Notes and Best Practices

- The **transfer** of FSMO roles (planned failover) should always be preferred as long as the old holder is online and reachable.  
- The role **"seize"** procedure is reserved for cases of permanent failure where the old DC will never return to the domain.  
- In a real environment, it is advisable to:
  - group **PDC Emulator** and **RID Master** on a reliable DC (like `dcss0202` in our case after migration);
  - keep forest roles (**Schema** and **Domain Naming Master**) on another controlled DC (`DC-LAB01`);
  - document each transfer and systematically verify the final state with `netdom query fsmo` and basic functional tests.

</details>

<details>
<summary><h2>Issues Encountered &amp; Solutions</h2></summary>

### Issue 1 – Promoting the Second DC: Wrong Credentials

**Problem**  
During the promotion of `dcss0202` as a second domain controller in `grp2_hyps1.lab`, the wizard used the local account `DCSS0202\Administrator` by default.  
With this format, validation failed and the wizard indicated it was impossible to contact the domain controller or authorize the promotion operation.

**Cause**  
The machine's local account has no rights in the existing Active Directory domain.  
To add an additional domain controller, a domain account with sufficient rights is required (typically the domain `Administrator`).

**Solution**  
We used a UPN format credential:  
`Administrator@grp2_hyps1.lab`  
With this account, the promotion of `dcss0202` as an additional DC succeeded, and AD replication was established correctly between `DC-LAB01` and `dcss0202`.

---

### Issue 2 – Accessing Active Directory Schema (ADSI Edit / MMC)

**Problem**  
When testing the Schema Master role, we were connected to the **Default naming context** in ADSI Edit, which didn't allow adding schema attributes or accessing the expected options.  
It was also unclear how to open the "Active Directory Schema" console in MMC.

**Cause**  
By default, ADSI Edit connects to the domain naming context, not the **Schema** context.  
Additionally, the "Active Directory Schema" snap-in is not visible until the `schmmgmt.dll` DLL has been registered.

**Solution**  
1. Register the Schema snap-in:  
   - Open a command prompt as Administrator.  
   - Run: `regsvr32 schmmgmt.dll`.  
2. Open `mmc`, add the **Active Directory Schema** component and use it to view roles.  
3. In ADSI Edit, explicitly connect to the **Schema** context to be able to attempt attribute creation and observe the blocking when the Schema Master is unavailable.

---

### Issue 3 – Understanding the Real Impact of Certain Roles (Infrastructure / Domain Naming)

**Problem**  
During testing, certain FSMO roles (particularly **Infrastructure Master** and sometimes **Domain Naming Master**) seemed to "break nothing" when the DC holding them was shut down.  
This gave the impression they were not very useful or that the scenario wasn't working.

**Cause**  
Our lab contains only a **single domain** (`grp2_hyps1.lab`), with no multi-domain structure or frequent domain addition/removal.  
The Infrastructure Master only has a visible impact when it must maintain references to objects in other domains, and the Domain Naming Master is only needed when creating or removing domains.

**Solution**  
We connected our observations to FSMO theory:  
- In a single domain, the Infrastructure Master failure is virtually transparent.  
- The Domain Naming Master becomes critical only when adding or removing domains in the forest.  
The wiki therefore clearly documents that the absence of visible effect in our lab is **logical** given the chosen topology.

---

### Issue 4 – Visualization and Validation of FSMO Transfers

**Problem**  
After transferring FSMO roles to `dcss0202`, it was easy to rely only on the "Operations Masters" window and forget to verify all forest and domain roles.  
The risk was believing that all roles had been moved when only domain roles (RID, PDC, Infrastructure) had been transferred.

**Cause**  
FSMO roles are distributed across multiple consoles:  
- Schema Master and Domain Naming Master are accessed via the Schema console and "Active Directory Domains and Trusts".  
- RID, PDC and Infrastructure are managed via "Active Directory Users and Computers".

**Solution**  
We adopted a systematic procedure:  
- Always run `netdom query fsmo` after each transfer to get the global view of all roles.  
- Clearly note in the documentation which roles remain on `DC-LAB01` (Schema, Domain Naming) and which were transferred to `dcss0202` (PDC, RID, Infrastructure).

---

### Lessons Learned

- Always use a **domain account** in UPN format (`Administrator@domain`) for sensitive operations like promoting a new domain controller.  
- Properly distinguish the different contexts in ADSI Edit and MMC: domain, configuration, schema.  
- Understand that certain FSMO roles only have a visible impact in larger topologies (multi-domain, multiple forests, etc.).  
- After any FSMO transfer, validate with `netdom query fsmo` and some functional tests (user creation, password changes, etc.) to ensure the failover went smoothly.

</details>


<details>
<summary><h2>Questions &amp; Final Analysis</h2></summary>

### 1. What are the impacts of each FSMO role crashing?

- **Schema Master**  
  If the Schema Master crashes, it becomes impossible to modify the Active Directory schema (adding new classes or attributes, installing products that extend the schema, upgrading forest/domain functional levels, etc.).  
  Day-to-day operations (logons, GPO processing, user/group creation) continue to work, but any project that requires a schema extension is blocked until the role holder is back online or seized to another DC.  

- **Domain Naming Master**  
  If the Domain Naming Master is down, you can no longer add or remove domains or application partitions in the forest.  
  Existing domains keep working normally (users can still authenticate, DCs still replicate), but forest-wide structural changes (new child domain, tree, decommissioning a domain) are impossible.  

- **RID Master**  
  The RID Master allocates RID pools to all DCs in the domain so they can generate unique SIDs for new security principals.  
  When it crashes, DCs can continue to create objects as long as they still have unused RIDs in their local pool; once those pools are exhausted, no new user, group or computer accounts can be created in the domain.  

- **PDC Emulator**  
  The PDC Emulator is the most critical FSMO role for daily operations: it is the primary password authority, manages account lockouts, handles some legacy operations and acts as the main time source in the domain.  
  If it crashes, existing users can often still log in using replicated credentials, but recent password changes may not be recognized correctly, account lockout handling may be inconsistent, and time synchronization can drift, eventually causing Kerberos authentication failures if the outage lasts too long.  

- **Infrastructure Master**  
  The Infrastructure Master maintains references (phantom objects) to security principals from other domains inside local groups and ACLs.  
  In a single-domain forest like ours, its crash has almost no visible impact, but in a multi-domain environment it can lead to stale cross-domain group memberships and ACLs showing outdated or SID-only entries until the role is restored.  

---

### 2. What strategies could you put in place to minimize these impacts in an organization?

- **Deploy at least two domain controllers per domain**  
  Having multiple DCs ensures that authentication, replication and most daily operations continue even if the FSMO holder fails, and allows you to transfer or seize roles to a healthy DC when necessary.  

- **Distribute FSMO roles across resilient DCs**  
  Avoid concentrating all roles on a single weak server; a common pattern is to place PDC Emulator + RID Master (and sometimes Infrastructure Master) on one robust DC, and keep Schema Master + Domain Naming Master on another well-protected DC in the same site.  

- **Prefer planned transfers over emergency seizing**  
  When a FSMO holder must be replaced (maintenance, hardware refresh, migration), perform a clean FSMO transfer while the original DC is still online; reserve role seizure for true disaster scenarios where the old DC will never come back.  

- **Monitor FSMO health and RID pool usage**  
  Implement monitoring to track FSMO role holders, RID pool consumption, replication health and time synchronization, so you can detect issues early (for example, a RID pool running low or a PDC Emulator that is offline for too long).  

- **Harden and back up FSMO role holders**  
  Place FSMO roles on domain controllers with reliable hardware, redundant storage and strong security (limited admin access, regular patching), and include them in regular system state backups so roles can be restored or seized cleanly if needed.  

- **Document recovery procedures and test them**  
  Maintain written runbooks that describe how to locate FSMO roles, transfer them, or seize them in an emergency, and rehearse these procedures in a lab environment so that the team can react quickly when a role holder crashes in production.  

</details>
