BEN LHAJ Rayane\
EL MAZANI Mohamed Mokhtar\
HOEDENAEKEN Nicolas\
ZEBIRI Saâd

<details>
<summary><h2>Overview</h2></summary>

This lab focused on deploying and configuring a complete Active Directory infrastructure on Windows Server 2025 within our Proxmox cluster. The goal was to set up a Domain Controller (DC) with integrated DNS, DHCP, and File Services, then join a client workstation to the domain and implement centralized management through Group Policy Objects (GPOs).[4][1]

</details>

<details>
<summary><h2>Prerequisites and Storage Configuration</h2></summary>

### Storage Issue and Resolution

Before starting the lab, we encountered a critical issue with our existing ZFS storage taking up too much space. According to the lab instructions, we needed to store relatively large ISO files (Windows Server 2025 and VirtIO drivers).[1][4]

**Problem**: The existing ZFS storage on local disks was consuming significant space and wasn't suitable for large ISOs.[4]

**Solution**: We decided to create a Directory storage instead of removing the ZFS pool (since we were using it for VMs from previous labs).[4]

### Creating Directory Storage

We created a new Directory storage at the hypervisor level (not Datacenter level, since we're in a cluster):[4]

```bash
ssh root@hyps0201

# Create directory for ISOs
mkdir -p /mnt/isos
chmod 755 /mnt/isos
```

Then in Proxmox interface:
1. Navigate to **hyps0201** → **Storage** (not Datacenter)
2. Click **Add** → **Directory**
3. Configuration:
   - ID: `local-iso`
   - Directory: `/mnt/isos`
   - Content: ☑ ISO image, ☑ Disk image
   - Nodes: All
   - Enable: ☑

### Downloading Required ISOs

We needed two ISOs for this lab:[1][4]

- Windows Server 2025 Standard Evaluation (provided by the school)
- VirtIO drivers for Windows (`virtio-win.iso`) from https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso

We uploaded both ISOs to the `local-iso` storage through the Proxmox interface.[4]

</details>

<details>
<summary><h2>Virtual Machine Creation</h2></summary>

### VM 1: DC-LAB01 (Domain Controller)

We created the first VM for our Domain Controller with the following specifications:[4]

**General Configuration**:
- VM ID: 4021
- Name: DC-LAB01
- Storage: stu02

**System Settings**:
- Machine: q35
- BIOS: SeaBIOS (important!)
- SCSI Controller: VirtIO SCSI single
- Qemu Agent: ☑

> ⚠️ **Critical Note**: We initially tried using OVMF (UEFI) but encountered boot issues. Switching to **SeaBIOS** resolved all boot problems.[4]

**Hardware**:
- CPU: 2 cores (type: host)
- RAM: 4096 MB
- Disk: 50 GB (SCSI 0, on stu02 storage)
- Network: Bridge vmbr0, **VLAN Tag: 20**, Model VirtIO

### VM 2: CLIENT-LAB01 (Client Workstation)

Similar configuration to DC-LAB01:[4]
- VM ID: 4023
- Name: CLIENT-LAB01
- RAM: 4096 MB
- CPU: 2 cores
- Disk: 50 GB
- Network: Bridge vmbr0, **VLAN Tag: 20**

</details>

<details>
<summary><h2>Windows Server Installation</h2></summary>

### Installing Windows Server 2025

We started both VMs and launched the Windows Server 2025 installer.[4]

### Critical Issue: VirtIO Drivers

**Problem**: During installation, the installer couldn't detect the 50GB disk because Windows doesn't include VirtIO SCSI drivers natively.[1][4]

**Solution**: 
1. Added the `virtio-win.iso` as a second CD/DVD drive in Proxmox
2. During Windows installation, clicked "Load driver"
3. Browsed to `E:\vioscsi\2k25\amd64`
4. Installed "Red Hat VirtIO SCSI controller" driver
5. The 50GB disk became visible ✅

### Installation Steps

We selected:
- Edition: **Windows Server 2025 Standard Evaluation (Desktop Experience)**
- Partitioning: Used entire 50GB unallocated space
- Administrator password: `Password123!`

Installation took approximately 15-20 minutes.[4]

### Post-Installation: Complete VirtIO Drivers

After Windows installation, we installed the full VirtIO driver suite:[4]

1. Opened File Explorer and navigated to the virtio-win CD
2. Launched `virtio-win-gt-x64.msi`
3. Completed full installation (network, storage, balloon, QEMU Guest Agent)
4. Restarted the VM

**Verification**:
```powershell
# Check VirtIO drivers
Get-WmiObject Win32_PnPSignedDriver | Where-Object {$_.DeviceName -like "*VirtIO*"} | Select-Object DeviceName, DriverVersion

# Check network adapter
Get-NetAdapter | Select-Object Name, InterfaceDescription, Status

# Check QEMU Guest Agent
Get-Service -Name "QEMU-GA"
```

</details>

<details>
<summary><h2>Domain Controller Configuration</h2></summary>

### Basic Server Configuration

#### Renaming the Server

```powershell
# Rename server
Rename-Computer -NewName "DC-LAB01" -Restart
```

#### Network Configuration - Critical Issue

**Problem**: After installation, we had no Internet connectivity from DC-LAB01.[4]

**Cause**: We forgot to configure the **VLAN Tag 20** in Proxmox when creating the VM.[4]

**Solution**:
1. In Proxmox → VM 4021 → Hardware → Network Device → Edit
2. Set **VLAN Tag: 20** ✅
3. Restarted the VM

After fixing the VLAN tag, we configured a static IP:[4]

```powershell
# Configure static IP
$InterfaceName = "Ethernet"
Remove-NetIPAddress -InterfaceAlias $InterfaceName -Confirm:$false -ErrorAction SilentlyContinue
Remove-NetRoute -InterfaceAlias $InterfaceName -Confirm:$false -ErrorAction SilentlyContinue

New-NetIPAddress -InterfaceAlias $InterfaceName -IPAddress 10.2.0.10 -PrefixLength 24 -DefaultGateway 10.2.0.254

# Configure DNS to point to itself
Set-DnsClientServerAddress -InterfaceAlias $InterfaceName -ServerAddresses "127.0.0.1"

# Verify
Get-NetIPAddress -InterfaceAlias $InterfaceName
Get-DnsClientServerAddress -InterfaceAlias $InterfaceName
```

#### Time Zone Configuration

```powershell
Set-TimeZone -Id "Romance Standard Time"
Get-TimeZone
```

#### Firewall (Disabled for Lab)

```powershell
Set-NetFirewallProfile -Profile Domain,Public,Private -Enabled False
Get-NetFirewallProfile | Select-Object Name, Enabled
```

### Installing Server Roles

We installed all required roles using PowerShell:[1][4]

```powershell
# Install Active Directory Domain Services
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools

# Install DNS Server
Install-WindowsFeature -Name DNS -IncludeManagementTools

# Install DHCP Server
Install-WindowsFeature -Name DHCP -IncludeManagementTools

# Install File Server
Install-WindowsFeature -Name FS-FileServer -IncludeManagementTools

# Verify installation
Get-WindowsFeature | Where-Object {$_.Installed -eq $true -and ($_.Name -like "*AD-Domain*" -or $_.Name -like "*DNS*" -or $_.Name -like "*DHCP*" -or $_.Name -like "*FS-File*")}
```

Installation took about 2-5 minutes.[4]

### Promoting to Domain Controller

We promoted the server as a Domain Controller with our chosen domain name:[1][4]

```powershell
Install-ADDSForest `
  -DomainName "grp2_hyps1.lab" `
  -DomainNetbiosName "GRP2HYPS1" `
  -InstallDns `
  -SafeModeAdministratorPassword (ConvertTo-SecureString "Password123!" -AsPlainText -Force) `
  -Force
```

Parameters used:[4]
- **DomainName**: grp2_hyps1.lab (DNS domain name, using .lab TLD as instructed)
- **DomainNetbiosName**: GRP2HYPS1 (NetBIOS name)
- **InstallDns**: Automatic DNS installation and configuration
- **SafeModeAdministratorPassword**: DSRM (Directory Services Restore Mode) password

The promotion took 3-5 minutes and **automatically restarted** the server.[4]

### Post-Promotion Login

After reboot, we logged in with:
- Username: `GRP2HYPS1\Administrator`
- Password: `Password123!`

> ⚠️ The username now includes the NetBIOS domain name.[4]

### Verifying Active Directory Installation

```powershell
# Complete AD diagnostic
dcdiag

# DNS-specific test
dcdiag /test:DNS

# Check FSMO roles
netdom query fsmo

# Verify domain
Get-ADDomain | Select-Object Name, Forest, DomainMode, NetBIOSName

# Verify domain controller
Get-ADDomainController | Select-Object Name, IPv4Address, IsGlobalCatalog
```

**Expected results**:[1][4]
- dcdiag: All tests "passed" ✅
- FSMO: All 5 roles on DC-LAB01
- Domain: grp2_hyps1.lab with NetBIOS GRP2HYPS1

</details>

<details>
<summary><h2>DHCP Configuration</h2></summary>

### Configuring DHCP Server

We configured the DHCP server according to lab requirements:[1][4]

```powershell
# Authorize DHCP server in Active Directory
Add-DhcpServerInDC -DnsName "DC-LAB01.grp2_hyps1.lab" -IPAddress 10.2.0.10

# Create DHCP scope
Add-DhcpServerv4Scope `
  -Name "Lab-Clients" `
  -StartRange 10.2.0.101 `
  -EndRange 10.2.0.111 `
  -SubnetMask 255.255.255.0 `
  -State Active

# Configure DHCP options (Gateway, DNS, Domain)
Set-DhcpServerv4OptionValue -ScopeId 10.2.0.0 `
  -Router 10.2.0.254 `
  -DnsServer 10.2.0.10 `
  -DnsDomain "grp2_hyps1.lab"

# Verify configuration
Get-DhcpServerv4Scope
Get-DhcpServerv4OptionValue -ScopeId 10.2.0.0
```

**DHCP Configuration**:[4]
- Scope: 10.2.0.101 - 10.2.0.111
- Gateway (Router): 10.2.0.254
- DNS Server: 10.2.0.10 (DC itself)
- DNS Domain: grp2_hyps1.lab

</details>

<details>
<summary><h2>Active Directory Structure</h2></summary>

### Creating Organizational Units (OUs)

Following the lab instructions, we created three OUs:[1][4]

```powershell
# Create Users OU
New-ADOrganizationalUnit -Name "Users" -Path "DC=grp2_hyps1,DC=lab"

# Create Groups OU
New-ADOrganizationalUnit -Name "Groups" -Path "DC=grp2_hyps1,DC=lab"

# Create Computers OU
New-ADOrganizationalUnit -Name "Computers" -Path "DC=grp2_hyps1,DC=lab"

# Verify
Get-ADOrganizationalUnit -Filter * | Select-Object Name, DistinguishedName
```

### Creating Users

We created a user account in our name as instructed:[1][4]

```powershell
# Create user
New-ADUser -Name "Melmzn Markus" `
  -GivenName "Melmzn" `
  -Surname "Markus" `
  -SamAccountName "melmzn" `
  -UserPrincipalName "melmzn@grp2_hyps1.lab" `
  -Path "OU=Users,DC=grp2_hyps1,DC=lab" `
  -AccountPassword (ConvertTo-SecureString "Password123!" -AsPlainText -Force) `
  -Enabled $true `
  -PasswordNeverExpires $true

# Verify
Get-ADUser -Identity "melmzn" | Select-Object Name, SamAccountName, UserPrincipalName, Enabled
```

### Creating Groups

We created the "Students" security group as required:[1][4]

```powershell
# Create Students group (Global Security Group)
New-ADGroup -Name "Students" `
  -GroupScope Global `
  -GroupCategory Security `
  -Path "OU=Groups,DC=grp2_hyps1,DC=lab"

# Add user to group
Add-ADGroupMember -Identity "Students" -Members "melmzn"

# Verify
Get-ADGroupMember -Identity "Students"
Get-ADUser -Identity "melmzn" -Properties MemberOf | Select-Object Name, MemberOf
```

</details>

<details>
<summary><h2>Client Configuration and Domain Join</h2></summary>

### Client Network Configuration

#### Critical Issue: VLAN Tag (Again!)

**Problem**: When trying to join the domain, the domain join menu was grayed out and we couldn't connect to the DC.[4]

**Cause**: We forgot to configure the **VLAN Tag 20** on CLIENT-LAB01 as well.[4]

**Solution**:
1. Proxmox → VM 4023 → Hardware → Network Device → Edit
2. Set **VLAN Tag: 20** ✅
3. Restarted the VM

> This was our second time making this mistake - lesson learned: **always verify VLAN configuration!**[4]

#### Renaming the Client

```powershell
Rename-Computer -NewName "CLIENT-LAB01"
```

#### DNS Configuration

We configured the client to use DHCP but manually set the DNS to point to our DC:[1][4]

```powershell
# Enable DHCP
Set-NetIPInterface -InterfaceAlias "Ethernet" -Dhcp Enabled

# Configure DNS manually (pointing to DC)
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses "10.2.0.10"

# Verify
Get-NetIPAddress -InterfaceAlias "Ethernet"
Get-DnsClientServerAddress -InterfaceAlias "Ethernet"
```

#### Connectivity Tests

Before joining the domain, we verified connectivity:[4]

```powershell
# Ping DC by IP
Test-Connection -ComputerName 10.2.0.10 -Count 2

# DNS resolution of domain
nslookup grp2_hyps1.lab

# DNS resolution of DC
nslookup DC-LAB01.grp2_hyps1.lab

# Test LDAP port
Test-NetConnection -ComputerName 10.2.0.10 -Port 389
```

All tests passed ✅[4]

### Joining the Domain

We joined the domain using PowerShell:[1][4]

```powershell
# Join domain (prompts for credentials and restarts)
Add-Computer -DomainName "grp2_hyps1.lab" -Credential (Get-Credential) -Restart
```

Credentials entered:
```
User name: GRP2HYPS1\Administrator
Password: Password123!
```

The system automatically restarted after successful domain join.[4]

### Testing Domain User Login

After reboot, we tested logging in with our domain user:[1][4]

1. On login screen, clicked **Other user**
2. Entered credentials:
   ```
   User name: melmzn
   Password: Password123!
   ```
3. **Login successful** ✅

**Verification**:
```powershell
# Check logged-in account
whoami
# Result: grp2hyps1\melmzn

# Check domain membership
(Get-WmiObject -Class Win32_ComputerSystem).Domain
# Result: grp2_hyps1.lab

# Check group membership
whoami /groups
# Should include: GRP2HYPS1\Students
```

### Moving Computer to Computers OU

By default, computers are placed in the built-in "Computers" container (not an OU). We moved CLIENT-LAB01 to our custom OU:[1][4]

On **DC-LAB01**, in Active Directory Users and Computers (ADUC):
1. Navigate to **grp2_hyps1.lab** → **Computers** container
2. Found **CLIENT-LAB01**
3. Right-click → Move...
4. Selected **OU=Computers**
5. OK

</details>

<details>
<summary><h2>Group Policy Configuration</h2></summary>

### Understanding GPOs

Group Policy Objects (GPOs) allow centralized management of users and computers. We created three GPOs as required by the lab.[1][4]

### GPO 1: Password Complexity Policy

We configured a password policy for the domain:[1][4]

1. Opened **Group Policy Management** console
2. Created new GPO named **"Password Policy"**
3. Linked to **grp2_hyps1.lab** domain
4. Edited GPO:
   - Computer Configuration → Policies → Windows Settings → Security Settings → Account Policies → Password Policy
   - Configured:
     - Minimum password length: **8 characters**
     - Password must meet complexity requirements: **Enabled**
     - Enforce password history: **5 passwords**
     - Maximum password age: **90 days**

### GPO 2: NTP Configuration

We configured time synchronization for all domain computers:[1][4]

1. Created new GPO named **"NTP Configuration"**
2. Linked to domain
3. Edited GPO:
   - Computer Configuration → Policies → Administrative Templates → System → Windows Time Service → Time Providers
   - Configured:
     - Configure Windows NTP Client: **Enabled**
     - NtpServer: **time.windows.com,0x9**
     - Type: **NTP**

### GPO 3: Allow RDP for Students

We enabled Remote Desktop access for the Students group:[1][4]

1. Created new GPO named **"Allow RDP for Students"**
2. Linked to **OU=Computers**
3. Edited GPO:
   - Computer Configuration → Policies → Windows Settings → Security Settings → Restricted Groups
   - Added **GRP2HYPS1\Students** to **Remote Desktop Users** group

**Testing RDP**:
```powershell
# On CLIENT-LAB01, verify Students group is in Remote Desktop Users
Get-LocalGroupMember -Group "Remote Desktop Users"

# Force GPO update
gpupdate /force

# From another machine, test RDP connection
mstsc /v:CLIENT-LAB01.grp2_hyps1.lab
```

### Verifying GPO Application

```powershell
# On CLIENT-LAB01, check applied GPOs
gpresult /r

# Generate detailed HTML report
gpresult /h C:\gpo_report.html

# Check specific GPO
Get-GPResultantSetOfPolicy -ReportType Html -Path C:\rsop.html
```

</details>

<details>
<summary><h2>Lab Questions and Answers</h2></summary>

### Question 1: What does "FSMO" stand for and what is the concept?

**FSMO** stands for **Flexible Single Master Operations**.[1][4]

In Active Directory, most operations use multi-master replication (any DC can make changes). However, certain critical operations must be performed by a single DC to prevent conflicts. These operations are handled by FSMO role holders.[4]

**The 5 FSMO roles are**:[4]

**Forest-wide roles** (1 per forest):
- **Schema Master**: Controls schema modifications
- **Domain Naming Master**: Controls adding/removing domains in the forest

**Domain-wide roles** (1 per domain):
- **PDC Emulator**: Primary time source, password changes, legacy authentication
- **RID Master**: Allocates RID pools to DCs for creating security principals
- **Infrastructure Master**: Maintains references between objects across domains

In our lab, DC-LAB01 holds all 5 FSMO roles since it's the only DC.[4]

### Question 2: What is a GPO and what is it for?

**GPO (Group Policy Object)** is a collection of settings that define system behaviors and configurations for users and computers in an Active Directory domain.[1][4]

**Purpose**:[4]
- **Centralized management**: Configure settings for multiple computers/users from one location
- **Security enforcement**: Enforce security policies (passwords, firewall, etc.)
- **Standardization**: Ensure consistent configurations across the organization
- **Automation**: Automatically apply settings without manual intervention

GPOs can configure:[4]
- Security settings (passwords, account lockout, user rights)
- Software installation and updates
- Scripts (startup, shutdown, logon, logoff)
- Folder redirection
- Registry settings
- Administrative templates

### Question 3: Security Groups vs Distribution Groups, and Security Group Scopes

**Security Group vs Distribution Group**:[1][4]

- **Security Group**: Used for assigning permissions to resources (files, folders, printers, etc.). Can also be used as an email distribution list.[4]
- **Distribution Group**: Used ONLY for email distribution lists in Exchange. Cannot be used for permissions.[4]

**Security Group Scopes**:[4]

1. **Domain Local** (DL):
   - Can contain: users, global groups, universal groups from any domain; domain local groups from same domain
   - Can be used: only in the same domain where it's created
   - Purpose: assigning permissions to resources

2. **Global** (G):
   - Can contain: users and global groups from the same domain only
   - Can be used: in any domain in the forest
   - Purpose: organizing users with similar needs

3. **Universal** (U):
   - Can contain: users, global groups, and universal groups from any domain
   - Can be used: in any domain in the forest
   - Purpose: spanning multiple domains (stored in Global Catalog)

**Best Practice: A-G-DL-P Strategy**:[4]
- **Accounts** → **Global groups** → **Domain Local groups** → **Permissions**
- Example: User (melmzn) → Global group (Students) → Domain Local group (File_Share_RW) → Permission (Read/Write on shared folder)

</details>

<details>
<summary><h2>Issues Encountered and Solutions</h2></summary>

### Issue 1: VLAN Tag Not Configured

**Problem**: No network connectivity on both DC-LAB01 and CLIENT-LAB01 initially.[4]

**Cause**: Forgot to set VLAN Tag 20 in Proxmox network configuration.[4]

**Solution**: Edited network device in Proxmox Hardware settings and set VLAN Tag to 20, then restarted VMs.[4]

**Lesson**: Always verify VLAN configuration during VM creation - this caught us twice![4]

### Issue 2: VirtIO Disk Not Detected

**Problem**: Windows installer couldn't see the 50GB disk during installation.[4]

**Cause**: Windows doesn't include VirtIO SCSI drivers natively.[1][4]

**Solution**: Mounted virtio-win.iso as second CD drive, loaded driver from `E:\vioscsi\2k25\amd64` during installation.[4]

**Lesson**: Always have virtio-win.iso ready when installing Windows on VirtIO hardware.[4]

### Issue 3: Boot Issues with UEFI

**Problem**: VM failed to boot properly with OVMF (UEFI) firmware.[4]

**Cause**: UEFI configuration can be complex and cause boot issues with Windows Server.[4]

**Solution**: Changed BIOS from OVMF to SeaBIOS in VM settings.[4]

**Lesson**: For Windows VMs on Proxmox, SeaBIOS is often more reliable and simpler than UEFI.[4]

### Issue 4: Domain Join Menu Grayed Out

**Problem**: Couldn't access domain join option on CLIENT-LAB01.[4]

**Cause**: No network connectivity (VLAN Tag issue again) + DNS not pointing to DC.[4]

**Solution**: Fixed VLAN Tag and configured DNS to point to 10.2.0.10.[4]

**Lesson**: DNS configuration is absolutely critical for domain operations. Always verify DNS before attempting domain join.[4]

### Issue 5: Computer in Wrong Container

**Problem**: CLIENT-LAB01 appeared in "Computers" container instead of "Computers" OU.[4]

**Cause**: By default, domain-joined computers are placed in the built-in "Computers" container, not custom OUs.[1][4]

**Solution**: Manually moved computer to OU=Computers using ADUC console.[4]

**Lesson**: Default computer location is a container, not an OU. Must manually move or use redircmp command to change default location.[4]

</details>

<details>
<summary><h2>Final Configuration Summary</h2></summary>

### Network Architecture

```
                 Internet
                     |
                     |
              ┌──────▼──────┐
              │  Firewall   │
              │ 10.2.0.254  │
              └──────┬──────┘
                     |
      ┌──────────────┴──────────────┐
      |         VLAN 20              |
      |       10.2.0.0/24            |
      └──────────────┬───────────────┘
                     |
      ┌──────────────┼───────────────┐
      |              |                |
 ┌────▼────┐    ┌───▼────┐     ┌────▼────┐
 │ DC-LAB01│    │CLIENT  │     │ DHCP    │
 │10.2.0.10│    │-LAB01  │     │ Pool    │
 │         │    │ DHCP   │     │10.2.0.  │
 │ Roles:  │    │        │     │101-111  │
 │ AD DS   │    │        │     └─────────┘
 │ DNS     │    │        │
 │ DHCP    │    │        │
 │ Files   │    │        │
 └─────────┘    └────────┘
```

### Active Directory Structure

```
grp2_hyps1.lab
├─ OU=Users
│   └─ melmzn (Melmzn Markus)
│
├─ OU=Groups
│   └─ Students (Global Security Group)
│       └─ Members: melmzn
│
└─ OU=Computers
    └─ CLIENT-LAB01
```

### Group Policy Objects

**GPO 1: Password Policy** (Linked to domain)
- Minimum length: 8 characters
- Complexity: Enabled
- History: 5 passwords
- Max age: 90 days

**GPO 2: NTP Configuration** (Linked to domain)
- NTP Server: time.windows.com
- Type: NTP

**GPO 3: Allow RDP for Students** (Linked to OU=Computers)
- Students → Remote Desktop Users

### Configuration Checklist

- [x] Storage configured (Directory storage for ISOs)
- [x] Windows Server 2025 installed on both VMs
- [x] VirtIO drivers installed
- [x] DC-LAB01 promoted to Domain Controller
- [x] Domain grp2_hyps1.lab created with NetBIOS GRP2HYPS1
- [x] DNS service configured and functional
- [x] DHCP service configured (10.2.0.101-111)
- [x] OUs created (Users, Groups, Computers)
- [x] User melmzn created in OU=Users
- [x] Group Students created in OU=Groups
- [x] melmzn added to Students group
- [x] CLIENT-LAB01 joined to domain
- [x] CLIENT-LAB01 moved to OU=Computers
- [x] Domain user login tested successfully
- [x] 3 GPOs created and linked
- [x] GPOs applied and verified
- [x] dcdiag tests all passed
- [x] RDP access tested for Students group

**Lab completed successfully!** 🎉

</details>

[1](https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/collection_cb5193cd-6aea-4556-8649-131ccb7870f4/678b68a1-6772-41a3-b388-ee39adc334a7/Labo3-Active-Directory-English.pdf)
[2](https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/collection_cb5193cd-6aea-4556-8649-131ccb7870f4/212656b9-a443-4a05-b984-3de266c0ae79/templateLab2.txt)
[3](https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/collection_cb5193cd-6aea-4556-8649-131ccb7870f4/ab73bac0-7cff-4d30-9d9a-c86682b33ad7/templateLab1.txt)
[4](https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/collection_cb5193cd-6aea-4556-8649-131ccb7870f4/f5b2eb7c-beb5-4f03-b65c-68673c81de17/TP_Active_Directory_Complet.md)