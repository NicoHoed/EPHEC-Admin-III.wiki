work in progress

---

BEN LHAJ Rayane\
EL MAZANI Mohamed Mokhtar\
HOEDENAEKEN Nicolas\
ZEBIRI Saâd

<details>
<summary><h2>Overview</h2></summary>

This lab focused on deploying and configuring Active Directory services on Windows Server. The goal was to set up a Domain Controller with integrated DNS and DHCP services, configure organizational units and user management through ADUC, and implement Group Policy Objects (GPOs) for domain-wide settings.

</details>

<details>
<summary><h2>Prerequisite - Storage Modification</h2></summary>

### Removing ZFS Storage

Before beginning the Active Directory deployment, we needed to reconfigure our storage for the large Windows Server ISO. We removed the ZFS storage pool previously created in Lab 1 from both hypervisors.

### Creating Directory Storage

We created a new Directory storage space:

- Created a Directory on each hypervisor
- Added the directory storage at the Datacenter level in Proxmox
- Enabled the 'ISO image' content type for storing Windows installation media

This provided sufficient space for the Windows Server ISO required for this lab.

</details>

<details>
<summary><h2>Windows Server Installation</h2></summary>

### VM Deployment

We deployed two Windows Server VMs with the following specifications:

- **Server VM**: Domain Controller role
- **Client VM**: Workstation to join the domain
- Virtual hard disk: 50GB maximum (to avoid excessive disk consumption)
- Network: Each VM placed in separate subnets

### VirtIO Driver Configuration

Since we used VirtIO hardware for better performance, we needed to install the corresponding drivers. We downloaded the VirtIO driver ISO from:

`https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso`

The VirtIO drivers were loaded during Windows installation to ensure proper disk and network recognition.

### Installation Process

We proceeded with the standard Windows Server 2025 installation on both VMs, configuring each with appropriate hostnames following our naming convention.

</details>

<details>
<summary><h2>Domain Controller Configuration</h2></summary>

### Initial Server Setup

We configured the first Windows Server with the following settings:

- Changed server name to follow our naming convention
- Set the correct time zone
- Configured static IP addressing in the VM subnet

### Role Installation

We installed the following server roles and features:

- **Active Directory Domain Services** (AD DS)
- **DNS Server**
- **DHCP Server**
- **File Sharing Services**

### Domain Controller Promotion

We promoted the server as a Domain Controller:

- Chose a domain name in the `.lab` TLD
- Completed the AD DS configuration wizard
- Configured forest and domain functional levels
- Set Directory Services Restore Mode (DSRM) password

### Post-Installation Verification

After restarting the server, we verified the installation:

- Ran `dcdiag` in command prompt to check domain controller health
- Ran `dcdiag /test:DNS` to verify DNS functionality
- Explored the DNS and DHCP management consoles

All diagnostic tests passed successfully, confirming the Domain Controller was properly configured.

</details>

<details>
<summary><h2>Active Directory Objects Management</h2></summary>

### Organizational Units Creation

We opened the Active Directory Users and Computers (ADUC) console from Server Manager → Tools menu.

At the root of our domain, we created three new Organizational Units (OUs):

- **users**: To contain user accounts
- **groups**: To contain security and distribution groups
- **computers**: To contain domain-joined machines

This hierarchical structure provides better organization than the default containers (builtin, Users, etc.).

### User and Group Configuration

We created the following AD objects:

- Created a user account in our name within the **users** OU
- Created a "students" security group within the **groups** OU
- Added our user account to the "students" group membership

### Client Workstation Domain Join

On the Windows client workstation:

- Configured the Domain Controller as the DNS server
- Joined the client to our `.lab` domain
- Moved the computer object to the **computers** OU in ADUC

We verified successful domain join by logging into the client workstation with our user account created on the Domain Controller.

</details>

<details>
<summary><h2>Group Policy Configuration</h2></summary>

### GPO Implementation

We configured Group Policy Objects to enforce domain-wide settings:

### NTP Configuration

We created a GPO to configure Network Time Protocol settings:

- Configured time synchronization across all domain members
- Ensured consistent time across the infrastructure

### Password Complexity Policy

We implemented a password complexity policy through GPO:

- Enforced minimum password length requirements
- Required password complexity (uppercase, lowercase, numbers, special characters)
- Configured password age and history settings

### RDP Access Configuration

We configured Remote Desktop Protocol access for the "students" group:

- Created a GPO to allow RDP connections
- Applied the policy to members of the "students" security group
- Verified RDP access from the client workstation

All GPO settings were successfully applied and verified across domain-joined machines.

</details>

<details>
<summary><h2>Validation and Testing</h2></summary>

### Domain Functionality Testing

We verified the following:

- DNS resolution working correctly between domain members
- DHCP lease assignment functioning properly
- User authentication successful on domain-joined clients
- Group membership reflected in user permissions

### GPO Verification

We confirmed that Group Policy Objects were applied:

- Ran `gpupdate /force` on client machines
- Verified NTP synchronization with `w32tm /query /status`
- Tested password complexity enforcement during password changes
- Confirmed RDP access for students group members

### Documentation Review

We reviewed the following questions as part of lab completion:

1. **FSMO roles**: Flexible Single Master Operations - special domain controller roles
2. **GPO purpose**: Group Policy Objects for centralized configuration management
3. **Security vs Distribution groups**: Security groups for permissions, Distribution for email; scopes include Domain Local, Global, and Universal

The Active Directory configuration has been successfully completed.

</details>