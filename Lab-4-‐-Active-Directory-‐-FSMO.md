BEN LHAJ Rayane  
EL MAZANI Mohamed Mokhtar  
HOEDENAEKEN Nicolas  
ZEBIRI Saâd

<details>
<summary><h2>Overview</h2></summary>

In this lab, we focused on understanding the practical operation and impact of **FSMO (Flexible Single Master Operations)** roles within an Active Directory infrastructure. We set up our environment using Windows Server 2022/2025 virtualized on Proxmox.

Our main goals for this session were to:
- Deploy two domain controllers (`DC-LAB01` and `dcss0202`) on the `grp2_hyps1.lab` domain.
- Verify how the FSMO roles were initially distributed.
- **Simulate a failure** of the master DC to observe exactly what stops working.
- Document and perform a clean **failover** procedure for specific roles.
</details>

<details>
<summary><h2>Initial Setup & FSMO Roles</h2></summary>

We started by configuring our two Domain Controllers for the `grp2_hyps1.lab` domain:
<img alt="Capture d&#39;écran 2025-11-22 092552" src="https://github.com/user-attachments/assets/9ac63588-f954-4ae0-a5f3-a5e0696ef79b" />

* **Primary DC:** `DC-LAB01` (10.2.0.10)
* **Secondary DC:** `dcss0202` (10.2.0.11)

To establish a baseline before our failure simulations, we checked the current role holders using the command `netdom query fsmo`. As expected for a fresh installation, **DC-LAB01** held all five roles initially:
<img alt="image" src="https://github.com/user-attachments/assets/6cc5c84e-98ec-4502-adb1-72bcb558008b" />

* Schema Master
* Domain Naming Master
* PDC Emulator
* RID Master
* Infrastructure Master

Before proceeding, we also verified that Active Directory replication was healthy between the two controllers using `repadmin /replsummary`. Everything was fully operational.

</details>

<details>
<summary><h2>Scenario 1: Schema Master</h2></summary>

**Context**
The **Schema Master** is the gatekeeper of the Active Directory structure. Since there is only **one** Schema Master per forest, we wanted to verify that the schema becomes read-only when this specific controller is down.

**Our Test**
1. We simulated a failure by shutting down the primary DC (`DC-LAB01`) in Proxmox.
<img alt="image" src="https://github.com/user-attachments/assets/01aea68f-0858-422b-8da6-fc9e1e057c4d" />


2. We logged into the secondary DC (`dcss0202`) with the `Administrator@grp2_hyps1.lab` account.
3. We opened **ADSI Edit** and attempted to create a new attribute in the Schema partition.

**Observations**
The system immediately blocked the operation. We received an error message stating that "this controller is not the schema master," confirming that `dcss0202` could not authorize the change on its own.



**Analysis**
This experiment confirms that the Schema Master role is strictly enforced. Without it, the AD structure is "frozen"—no new classes or attributes can be added. However, this did not impact standard network operations for existing users.

</details>

<details>
<summary><h2>Scenario 2: Domain Naming Master</h2></summary>

**Scenario Description**
The **Domain Naming Master** is responsible for maintaining the uniqueness of domain names across the forest. Our goal was to determine if daily operations or forest structural changes would be affected by its absence.

**Procedure Performed**
We performed a comparative test on the secondary controller, `dcss0202`:
1. **Baseline:** While `DC-LAB01` was online, we launched the "Active Directory Domains and Trusts" console and started the wizard to create a new child domain. The wizard successfully contacted the master to verify name uniqueness.
2. **Simulation:** We then shut down `DC-LAB01` via Proxmox to simulate a total failure of the role holder.
<img alt="image" src="https://github.com/user-attachments/assets/0d2c452f-58e4-47ed-a4a4-6d0f2a7c9292" />

3. **Test:** We re-attempted the exact same domain creation procedure from `dcss0202`.
<img alt="image" src="https://github.com/user-attachments/assets/f629284c-a266-4c04-842d-40fcd3ffc2b8" />

**Observations**
The wizard failed almost immediately during the second attempt. It displayed an error message indicating that the Domain Naming Master could not be contacted.
<img alt="image" src="https://github.com/user-attachments/assets/8397d024-31f3-448b-be55-f4c3a3fcb4f4" />

However, we noted that operations within the existing `grp2_hyps1.lab` domain (like browsing users or computers) continued to function without issues.

**Analysis**
This test highlights that the Domain Naming Master is not critical for minute-by-minute operations. Its failure effectively **freezes the forest topology**—preventing the addition or removal of domains—but does not impact authentication or GPOs within existing domains. In a production environment, this allows time to plan a role seizure rather than rushing a fix.

</details>

<details>
<summary><h2>Scenario 3: RID Master</h2></summary>

### Scenario Description

The **RID Master** (Relative ID Master) is a domain-level FSMO role that plays a crucial logistical role: it distributes "blocks" of RIDs to all domain controllers. These RIDs are essential because every time a security object (like a user, group, or computer) is created, it needs a unique SID. This SID is made up of the Domain SID plus a unique RID.

The RID Master ensures that two different DCs never receive the same range of RIDs, preventing SID conflicts. If this role becomes unavailable for too long, the domain controllers will eventually run out of their local RID "stock" and will be unable to create new accounts.

In our lab setup, `DC-LAB01.grp2_hyps1.lab` initially held this role for the `grp2_hyps1.lab` domain, while `dcss0202` was the secondary controller.

### Procedure Performed

We followed a step-by-step process to verify the resilience of the RID mechanism:

1.  First, we connected to `DC-LAB01` and verified the role distribution using the command `netdom query fsmo`. This confirmed that **DC-LAB01** was indeed the **RID Master**.
   <img alt="image" src="https://github.com/user-attachments/assets/06393386-b200-4f1b-87e2-45aa5aeb1967" />

2.  While `DC-LAB01` was still **online**, we switched to `dcss0202` and created several test user accounts in the "Active Directory Users and Computers" console. This step allowed us to verify that `dcss0202` was correctly consuming RIDs from its local pool, which had been pre-allocated by the master.
  <img alt="image" src="https://github.com/user-attachments/assets/551287ad-3b93-4faf-80ff-1c6d64122b30" />

3.  We then proceeded to the failure simulation by **shutting down `DC-LAB01`** via the Proxmox interface. This left `dcss0202` as the only operational domain controller.
<img alt="image" src="https://github.com/user-attachments/assets/1fe72489-efec-4bf1-95f1-f7f2c7f1658f" />

4.  Finally, from the now isolated `dcss0202`, we attempted to create a new batch of users (about 10 accounts) to see if the absence of the master would block the creation process.

### Observations

We observed that immediately after shutting down `DC-LAB01`, creating new users on `dcss0202` **continued to work without any issues**. This is because the secondary DC still had a reserve of RIDs in its local pool that was allocated before the crash. Since `dcss0202` draws from this local block, it doesn't need to contact the RID Master for every single creation, ensuring the SIDs remain unique.

However, we understand that this autonomy is temporary. If we had continued creating objects on a massive scale (for example, using a script to create hundreds of users), the local RID pool would eventually empty. At that specific moment, `dcss0202` would try to contact the RID Master to request a **new block**. Since `DC-LAB01` is offline, this request would fail.

If that point were reached, any attempt to create a user or group would result in an error message indicating a RID allocation problem. In our small lab environment, we didn't reach the end of the pool, but this behavior illustrates exactly what would happen in production during a prolonged outage.


### Analysis

This experiment highlights that the RID Master acts as a **central wholesale distributor** for identifiers. It manages the global registry and allocates blocks (usually 500 RIDs at a time) to each DC. This design is clever because it avoids SID collisions while allowing each DC to function autonomously for a significant amount of time.

Therefore, the failure of the RID Master has **no immediate impact** on existing users or even on the creation of a moderate number of new objects. The problem only arises when the local pool is exhausted. In a production environment, it is highly recommended to place the RID Master on a reliable server (often alongside the PDC Emulator) and to monitor the consumption of RID pools to detect anomalies before a complete saturation occurs.

</details>

<details>
<summary><h2>Scenario 4: PDC Emulator</h2></summary>

### Scenario Description

The **PDC Emulator** is arguably the most critical FSMO role for the daily user experience. It acts as the central authority for several key functions: it manages recent password changes, handles account lockouts to prevent brute force attacks, supports legacy NT4 clients, and arguably most importantly, serves as the **master time source** for the entire domain.

In our infrastructure, `DC-LAB01.grp2_hyps1.lab` held this role initially, ensuring that password updates were immediate and time was synchronized across all machines.

### Procedure Performed

To understand the impact of losing the PDC, we conducted a "Before vs. After" test sequence:

1.  **Verification:** We first confirmed that `DC-LAB01` was holding the PDC Emulator role using the command `netdom query fsmo`.
   <img alt="image" src="https://github.com/user-attachments/assets/06393386-b200-4f1b-87e2-45aa5aeb1967" />

2.  **Baseline Test (Online):** While `DC-LAB01` was running, we changed the password of a test user from a client machine joined to the domain. We immediately verified the login with this new user on a different session. Everything worked instantly because the PDC updated the credentials right away.

3.  **Simulation:** We then **shut down `DC-LAB01`** via Proxmox, leaving `dcss0202` as the only available DC.
    <img alt="image" src="https://github.com/user-attachments/assets/c2e92041-fb06-4ec5-bb63-3dd984c60d1a" />

4.  **Degraded Mode Test (Offline):** With the master offline, we repeated the operations:
    * We changed the password for the same user again from the client.
    * We attempted to log in on different machines using both the old and the new password.
    * We observed the behavior regarding delays or inconsistencies during authentication.
    *(ps: screen des tentatives de changement de mot de passe et login a rajouter ici)*

5.  **Time Synchronization:** We also monitored the time evolution on the clients. Before the failure, they synced with `DC-LAB01`. After the failure, we watched to see if `dcss0202` could take over or if drift occurred.

### Observations

The difference in behavior was noticeable. When `DC-LAB01` (PDC Emulator) was available, password changes were applied almost instantly: after modification, the user could log in with their new password and the old one was rejected immediately. Account lockouts were also properly centralized.

After shutting down `DC-LAB01`:
* **Logins:** Users could still log in using their existing passwords (thanks to `dcss0202` and cached credentials).
* **Password Changes:** This became more sensitive. Without the PDC to instantly replicate the change, we observed that the system was less responsive, with potential delays or temporary inconsistencies between the old and new password.
* **Time:** Regarding time, while we didn't see a massive immediate drift in a short lab session, the clients lost their authoritative time source. In a longer outage, this would lead to clock drift.

### Analysis

This scenario highlights that the PDC Emulator is the "heartbeat" of the domain for users. Its failure doesn't crash the network immediately, but it significantly degrades the reliability of authentication and time synchronization.

The main risks of a prolonged PDC outage are:
1.  **Authentication issues:** Password changes and account lockouts stop being centralized, leading to confusion.
2.  **Time Drift:** If the PDC is down for too long, clocks will drift. Since Kerberos relies heavily on timestamps (usually within a 5-minute tolerance), this eventually causes all authentication to fail.

In a real architecture, it is best practice to host this role on a highly reliable DC (often paired with the RID Master), configure it to sync with a trusted external NTP source, and have a clear plan to transfer or seize the role to a second DC (`dcss0202` in our case) if `DC-LAB01` fails permanently.

</details>

<details>
<summary><h2>Scenario 5: Infrastructure Master</h2></summary>

### Scenario Description

The **Infrastructure Master** is a domain-level role designed to keep track of references to objects located in *other* domains. For example, if a user from Domain A is added to a group in Domain B, the Infrastructure Master ensures the reference (GUID, SID, DN) stays updated so that the group lists show names, not just raw SIDs.

In our specific laboratory environment, `grp2_hyps1.lab` is the **only domain** in the forest. `DC-LAB01` held this role initially. Since we don't have a multi-domain structure with cross-domain group memberships, we hypothesized that this role's failure would have a very different behavior compared to the others.

### Procedure Performed

We followed a standard testing procedure to verify this hypothesis:

1.  **Verification:** We started by checking the FSMO role distribution on `DC-LAB01` using `netdom query fsmo`, confirming it was indeed the Infrastructure Master.
<img alt="image" src="https://github.com/user-attachments/assets/06393386-b200-4f1b-87e2-45aa5aeb1967" />

2.  **Baseline Operations:** We set up some basic operations: adding test users to security groups and verifying permissions on `dcss0202` while the environment was healthy.
<img alt="image" src="https://github.com/user-attachments/assets/877ab2bc-01fb-468f-9617-cabef85bc651" />
<img alt="image" src="https://github.com/user-attachments/assets/b308e0c2-0e42-43ea-b3b6-cccfe90e2beb" />


3.  **Simulation:** We then **shut down `DC-LAB01`** via the Proxmox interface, effectively killing the Infrastructure Master role.
    <img alt="image" src="https://github.com/user-attachments/assets/01aea68f-0858-422b-8da6-fc9e1e057c4d" />

4.  **Testing in Isolation:** With only `dcss0202` online, we reproduced the same operations:
    * We added and removed users from various groups.
    * We checked the member lists and Access Control Lists (ACLs) to see if any "raw" SIDs or inconsistencies appeared.
    

### Observations

In our **single-domain** context, the failure of the Infrastructure Master had **absolutely no visible impact**.
Adding users to groups continued to work normally, and all names resolved correctly in the administration consoles. This confirmed our theory: since there were no "phantom objects" (references to other domains) to update, the Infrastructure Master effectively had no work to do.

### Analysis

This scenario is an excellent illustration of how network topology dictates the importance of FSMO roles.
* **In a multi-domain forest:** This role is critical. If it fails, administrators might see raw SIDs instead of user names in group memberships, which causes confusion.
* **In a single-domain forest (like ours):** The role is virtually transparent.

All common operations (authentication, group management) functioned perfectly because `dcss0202` could resolve all local objects natively. It demonstrates that not all FSMO failures are equally catastrophic; it depends entirely on the complexity of the AD Forest.

</details>


<details>
<summary><h2>FSMO Role Failover</h2></summary>

### Objective

After analyzing the chaos caused by simulating failures, our next logical step was to perform a **planned failover** (or transfer). Unlike the "seize" method used in disasters, a transfer is a clean, negotiated migration between two online controllers.

Our goal was to move specific roles from `DC-LAB01` to our secondary controller, `dcss0202`, to balance the load or simulate a server decommissioning. We decided to transfer the three domain-level roles:
- **PDC Emulator**
- **RID Master**
- **Infrastructure Master**

We deliberately left the two forest-level roles (**Schema Master** and **Domain Naming Master**) on `DC-LAB01`. This split is a consistent configuration for a small lab, ensuring that forest-wide changes remain managed by the primary DC while daily domain operations move to the new server.

### Transfer Procedure (GUI)

We opted to use the graphical interface for this operation. A key detail is that we initiated the transfer **from `dcss0202`** (the destination), effectively "pulling" the roles towards it.

1.  We logged into `dcss0202` with a Domain Admin account and opened the **Active Directory Users and Computers** console (`dsa.msc`).
2.  We right-clicked the domain root **`grp2_hyps1.lab`** and selected **Operations Masters...**.
3.  This opened a window with three tabs corresponding to the roles we wanted to move: **RID**, **PDC**, and **Infrastructure**.

For each role, we followed the same workflow:
* We checked the "Current Operations Master" (which was `DC-LAB01`).
* We verified the "Target" was indeed `dcss0202` (if it wasn't, we would have used the "Change..." button to select it).
* We clicked **Change** and confirmed the prompt.
* The system confirmed the successful transfer.

We repeated this for PDC.
<img alt="image" src="https://github.com/user-attachments/assets/4df43fb0-25ec-4d60-84bf-7087c5b4ab31" />
<img alt="image" src="https://github.com/user-attachments/assets/a1291fa9-12fd-4787-acd3-b51bb6e2ba80" />


### Verification After Failover

 "Trust, but verify." To ensure the migration was not just a GUI illusion, we went back to the command line on one of the controllers and ran:

`netdom query fsmo`

The output confirmed our new topology:
* **Schema Master:** DC-LAB01.grp2_hyps1.lab (Unchanged)
* **Domain Naming Master:** DC-LAB01.grp2_hyps1.lab (Unchanged)
* **PDC Emulator:** dcss0202.grp2_hyps1.lab (Moved)
* **RID Master:** DC-LAB01.grp2_hyps1.lab (Unchanged)
* **Infrastructure Master:** DC-LAB01.grp2_hyps1.lab (Unchanged)

<img alt="image" src="https://github.com/user-attachments/assets/ea75ff4f-7bec-4f67-96eb-f074d51a8d39" />

To be absolutely sure, we performed a few functional "sanity checks":
1.  We created a new user to ensure `dcss0202` was correctly distributing RIDs.
2.  We changed a password to verify `dcss0202` was acting as the new PDC Emulator.
3.  We ran `repadmin /replsummary` to ensure the two servers were still replicating changes correctly.

All tests passed, proving the transfer was seamless for the end-users.

### Notes and Best Practices

Through this lab, we noted several key takeaways for real-world administration:
* **Transfer vs. Seize:** A **transfer** is always the preferred method when the original DC is healthy. The **"seize"** command is a destructive last resort, only to be used if the original DC is dead and will *never* return to the network.
* **Role Placement:** It is good practice to group the **PDC Emulator** and **RID Master** on the same reliable DC, as they are the most chatty roles.
* **Documentation:** Every time a role is moved, it must be documented and verified immediately. Leaving a role on a forgotten server can lead to issues during upgrades or backups later on.

</details>

<details>
<summary><h2>Issues Encountered & Solutions</h2></summary>

### Issue 1 – Promoting the Second DC: Wrong Credentials

**The Challenge**
When we started the promotion wizard to turn `dcss0202` into a domain controller, the validation process kept failing. The wizard claimed it couldn't contact the domain or authorize the operation.
<img alt="Capture d&#39;écran 2025-11-22 104000" src="https://github.com/user-attachments/assets/477f0d37-cfec-471e-a3d0-1916956775b4" />

**The Fix**
We realized that by default, the wizard was trying to authenticate using the **local** administrator account (`DCSS0202\Administrator`), which obviously has no rights on the `grp2_hyps1.lab` domain.

<img width="900" height="643" alt="Capture d&#39;écran 2025-11-22 104554" src="https://github.com/user-attachments/assets/a0af1a7e-fb3c-4b5b-8697-8ccb8c22245d" />

We fixed this by explicitly providing the credentials in UPN format: `Administrator@grp2_hyps1.lab`. Once we used the domain account, the promotion proceeded immediately, and replication with `DC-LAB01` was established.



### Issue 2 – Accessing Active Directory Schema (ADSI Edit / MMC)

**The Challenge**
For Scenario 1, we needed to modify the Schema. However, we hit two roadblocks:
1.  In **ADSI Edit**, we couldn't find the option to add attributes.
2.  We couldn't find the "Active Directory Schema" console in the standard MMC list.

**The Fix**
We learned that these tools are hidden or context-specific by default.
* **For ADSI Edit:** We were connected to the "Default naming context". We had to right-click and explicitly connect to the **Schema** naming context to see the attributes.
* **For MMC:** The Schema snap-in is not registered by default. We had to open a command prompt and run `regsvr32 schmmgmt.dll`. Only after this command could we add the snap-in to our console and view the role.



### Issue 3 – Understanding the Real Impact of Certain Roles

**The Challenge**
During our tests for the **Infrastructure Master** and **Domain Naming Master**, shutting down the controller seemed to "break nothing." At first, we thought our simulation was flawed because everything (user management, logins) kept working perfectly.

**The Explanation**
We realized this lack of impact was actually **logical** given our topology.
* The **Infrastructure Master** is only critical when you have users from one domain in groups of another. Since we have a **single domain**, this role has no work to do.
* The **Domain Naming Master** is only needed when adding/removing domains. Since we weren't doing that, daily operations were unaffected.
We updated our documentation to clarify that "no visible error" was the *expected result* for a single-domain lab.



### Issue 4 – Visualization and Validation of FSMO Transfers

**The Challenge**
After using the GUI to transfer roles to `dcss0202`, we almost made the mistake of assuming *all* roles had moved. However, the "Operations Masters" tab in "Active Directory Users and Computers" only handles 3 out of 5 roles (RID, PDC, Infrastructure).

**The Fix**
To avoid confusion caused by the roles being split across different consoles, we adopted a strict verification rule: **always use the command line**.
By running `netdom query fsmo` after the transfer, we clearly saw that while the 3 domain roles had moved, the 2 forest roles (Schema, Domain Naming) remained on `DC-LAB01`. This command gave us the single source of truth.



### Lessons Learned

* **Credentials Matter:** Always pay attention to the account context (Local vs. Domain). Using `Administrator@domain` avoids ambiguity during promotions.
* **Context is Key:** In ADSI Edit, you are not always looking at the whole directory. Selecting the right "Naming Context" (Schema, Configuration, Domain) is crucial.
* **Topology Dictates Impact:** Don't expect catastrophic failures for every FSMO role. In a simple single-domain forest, some roles are essentially dormant.
* **Trust the Command Line:** GUIs can be misleading or fragmented (splitting roles across 3 different consoles). `netdom query fsmo` is the only reliable way to get a snapshot of the entire forest state in one go.

</details>


<details>
<summary><h2>Questions & Final Analysis</h2></summary>

### 1. What are the impacts of each FSMO role crashing?

Based on our simulations, we can categorize the impact of FSMO failures into three distinct levels of criticality:

**A. The "Silent" Failures (Forest Roles)**
* **Schema Master:** If this role crashes, daily operations (logins, file access) are completely unaffected. The impact is purely administrative: we cannot modify the AD structure (like adding attributes for a new software or upgrading the functional level) until it is restored.
* **Domain Naming Master:** Similarly, a crash here is invisible to users. The only restriction is that we cannot add or remove domains from the forest. The existing topology effectively becomes "read-only."

**B. The "Delayed" Failure (RID Master)**
* **RID Master:** As we observed in Scenario 3, this failure acts like a time bomb. Since every DC has a local "buffer" of RIDs, the network functions normally for a while. The crash only becomes a blocking issue when a DC exhausts its local pool and cannot ask the master for a new block, preventing the creation of any new security principals.

**C. The "High Visibility" Failures (PDC & Infrastructure)**
* **PDC Emulator:** This is undoubtedly the most critical role. A crash here degrades the user experience immediately: password changes may not replicate, account lockouts become inconsistent, and—most dangerously—the domain loses its authoritative time source. Long-term outages here can break Kerberos authentication entirely due to clock drift.
* **Infrastructure Master:** In our single-domain lab, this was invisible. However, our research confirms that in a multi-domain environment, a crash here would lead to "stale" group memberships, where users from other domains appear as raw SIDs instead of resolved names.

---

### 2. What strategies could you put in place to minimize these impacts in an organization?

To secure an Active Directory infrastructure against these failures, we recommend the following "defense in depth" strategy:

**1. Redundancy is Key**

Never run a domain on a single server. By deploying at least **two Domain Controllers**, we ensure that authentication and replication survive a single server failure. This also gives us a surviving partner to seize roles to if necessary.

**2. Smart Role Placement**
Don't put all your eggs in one basket. A common best practice is to split the roles based on their load:
* Place the **PDC Emulator** and **RID Master** on a high-performance DC (since they are the most solicited).
* Keep the **Schema** and **Domain Naming** roles on a separate, well-protected DC.

**3. "Transfer" First, "Seize" Last**
We learned that **Seizing** a role is a destructive action (the old DC must never come back online). Therefore, our procedure should always be to attempt a graceful **Transfer** first. Seizing is the "nuclear option" reserved for permanent hardware deaths.

**4. Proactive Monitoring**
We shouldn't wait for a user to complain that they can't log in. We need monitoring tools to track:
* **Time Drift** (to save the PDC).
* **RID Pool Levels** (to detect RID Master issues).
* **Replication Health** (using tools like `repadmin`).

**5. Documentation & Drills**
Finally, technology fails. The best defense is a written "Disaster Recovery Plan." Teams should regularly practice the steps we performed in this lab (transferring and seizing roles) in a test environment so they don't panic when it happens in production.

</details>

<details>
<summary><h1>Tips, Troubleshooting & FAQ</h1></summary>

<details>
<summary><h2>How to migrate RID/PDC ?</h2></summary>

If you add a new domain controller and you want to transfer the RID master or PDC role :

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/4-1.png)

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/4-2.png)

You can choose between RID and PDC on this window :

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/4-3.png)
![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/4-4.png)

The transfer can only be done if both servers are online. If the master is not working, you should use the `ntdsutil` command to **Seize** the role.

The PDC Emulator purppose is :

- **Time Source**: It serves as the authoritative reference server for time synchronization across the entire domain.
    
- **Password Management**: It processes password changes as a priority to prevent conflicts and ensure immediate logins work across different controllers.
    
- **Account Lockout**: It centralizes failed login attempts to consistently enforce account lockout policies (anti-brute force).

If the PDC is down, the following things can happen :

- **Time Drift**: In the long term, client clocks will drift away from the correct time. If the time offset exceeds 5 minutes, **Kerberos** authentication will fail completely.
    
- **Authentication Issues**: If a user updates their password on one Domain Controller (DC) and tries to log in using another, there may be a delay or a login refusal because the PDC is unavailable to validate the change immediately.
    
- **Lockout Inconsistency**: An account might be correctly locked out on one DC but remain accessible on another due to the lack of a central authority for failed attempts.

</details>
</details>