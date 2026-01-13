BEN LHAJ Rayane\
EL MAZANI Mohamed Mokhtar\
HOEDENAEKEN Nicolas\
ZEBIRI Saâd

<details>
<summary><h2>Overview</h2></summary>

This lab focused on deploying and configuring a complete Active Directory infrastructure on Windows Server 2025 within our Proxmox cluster. The goal was to set up a Domain Controller (DC) with integrated DNS, DHCP, and File Services, then join a client workstation to the domain and implement centralized management through Group Policy Objects (GPOs).

</details>

<details>
<summary><h2>Prerequisites and Storage Configuration</h2></summary>

### Storage Issue and Resolution

Before starting the lab, we encountered a critical issue with our existing ZFS storage taking up too much space. According to the lab instructions, we needed to store relatively large ISO files (Windows Server 2025 and VirtIO drivers).

**Problem**: The existing ZFS storage on local disks was consuming significant space and wasn't suitable for large ISOs.

![1](https://github.com/NicoHoed/Admin-III/blob/main/doc/3-1.png)

![2](https://github.com/NicoHoed/Admin-III/blob/main/doc/3-2.png)

### Creating Directory Storage

We created a new Directory storage at the hypervisor level (not Datacenter level, since we're in a cluster):

![3](https://github.com/NicoHoed/Admin-III/blob/main/doc/3-3.png)

We needed two ISOs for this lab:

- Windows Server 2025
- VirtIO drivers for Windows (`virtio-win.iso`) from https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso

![4](https://github.com/NicoHoed/Admin-III/blob/main/doc/3-4.png)

![5](https://github.com/NicoHoed/Admin-III/blob/main/doc/3-5.png)

</details>

<details>
<summary><h2>Virtual Machine Creation</h2></summary>

![6](https://github.com/NicoHoed/Admin-III/blob/main/doc/3-6.png)

![7](https://github.com/NicoHoed/Admin-III/blob/main/doc/3-7.png)

![8](https://github.com/NicoHoed/Admin-III/blob/main/doc/3-8.png)

![9](https://github.com/NicoHoed/Admin-III/blob/main/doc/3-9.png)

⚠️ **Critical Note**: We initially tried using OVMF (UEFI) but encountered boot issues. Switching resolved all boot problems :

![10](https://github.com/NicoHoed/Admin-III/blob/main/doc/3-10.png)

</details>

<details>
<summary><h2>Windows Server Installation</h2></summary>

### Installing Windows Server 2025

We started the VM and launched the Windows Server 2025 installer.

![11](https://github.com/NicoHoed/Admin-III/blob/main/doc/3-11.png)

![12](https://github.com/NicoHoed/Admin-III/blob/main/doc/3-12.png)

### Drivers

During installation, the installer couldn't detect the 50GB disk because Windows doesn't include drivers natively.

**Solution**: 

![13](https://github.com/NicoHoed/Admin-III/blob/main/doc/3-13.png)

![14](https://github.com/NicoHoed/Admin-III/blob/main/doc/3-14.png)

![15](https://github.com/NicoHoed/Admin-III/blob/main/doc/3-15.png)

Installation took approximately 15-20 minutes.

![16](https://github.com/NicoHoed/Admin-III/blob/main/doc/3-16.png)

### Post-Installation VirtIO Drivers

After installing Windows, we spent a long time debugging Wi‑Fi and driver issues :

![17](https://github.com/NicoHoed/Admin-III/blob/main/doc/3-17.png)

![18](https://github.com/NicoHoed/Admin-III/blob/main/doc/3-18.png)

![19](https://github.com/NicoHoed/Admin-III/blob/main/doc/3-19.png)

After hours of troubleshooting and exploring all the Windows menus, we realized that we had forgotten to specify VLAN 20 there :

![20](https://github.com/NicoHoed/Admin-III/blob/main/doc/3-20.png)

</details>

<details>
<summary><h2>Domain Controller Configuration</h2></summary>

### Basic Server Configuration

#### Renaming the Server

```powershell
# Rename server
Rename-Computer -NewName "DC-LAB01" -Restart
```

#### Network Configuration

We configured a static IP:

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

We installed all required roles using PowerShell:

```powershell
# Install Active Directory Domain Services
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools

# Install DNS Server
Install-WindowsFeature -Name DNS -IncludeManagementTools

# Install DHCP Server
Install-WindowsFeature -Name DHCP -IncludeManagementTools

# Install File Server
Install-WindowsFeature -Name FS-FileServer -IncludeManagementTools
```

Installation took about 2-5 minutes.

![alt](https://github.com/NicoHoed/Admin-III/blob/main/doc/Screenshot%202025-11-23%20at%2017.56.42.png)

### Promoting to Domain Controller

We promoted the server as a Domain Controller with our chosen domain name:

```powershell
Install-ADDSForest `
  -DomainName "grp2_hyps1.lab" `
  -DomainNetbiosName "GRP2HYPS1" `
  -InstallDns `
  -SafeModeAdministratorPassword (ConvertTo-SecureString "Password123!" -AsPlainText -Force) `
  -Force
```

Parameters used:
- **DomainName**: grp2_hyps1.lab (DNS domain name, using .lab TLD as instructed)
- **DomainNetbiosName**: GRP2HYPS1 (NetBIOS name)
- **InstallDns**: Automatic DNS installation and configuration
- **SafeModeAdministratorPassword**: DSRM (Directory Services Restore Mode) password

The promotion took 3-5 minutes and **automatically restarted** the server.

### Post-Promotion Login

After reboot, we logged in with:
- Username: `GRP2HYPS1\Administrator`
- Password: `*****`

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
- dcdiag: All tests "passed"
- FSMO: All 5 roles on DC-LAB01
- Domain: grp2_hyps1.lab with NetBIOS GRP2HYPS1

</details>

<details>
<summary><h2>DHCP Configuration</h2></summary>

### Configuring DHCP Server

We configured the DHCP server according to lab requirements:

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

**DHCP Configuration**:
- Scope: 10.2.0.101 - 10.2.0.111
- Gateway (Router): 10.2.0.254
- DNS Server: 10.2.0.10 (DC itself)
- DNS Domain: grp2_hyps1.lab

</details>

<details>
<summary><h2>Active Directory Structure</h2></summary>

### Creating Organizational Units (OUs)

Following the lab instructions, we created three OUs:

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

We created a user account in our name as instructed:

```powershell
# Create user
New-ADUser -Name "Melmzn" `
  -GivenName "Melmzn" `
  -Surname "MOHAMED" `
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

We created the "Students" security group as required:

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

#### Critical Issue: VLAN Tag (Again)

**Problem**: When trying to join the domain, the domain join menu was grayed out and we couldn't connect to the DC.

**Cause**: We forgot to configure the **VLAN Tag 20** on CLIENT-LAB01 as well.

**Solution**:
1. Proxmox → VM 4023 → Hardware → Network Device → Edit
2. Set **VLAN Tag: 20**
3. Restarted the VM

> This was our second time making this mistake

#### Renaming the Client

```powershell
Rename-Computer -NewName "CLIENT-LAB01"
```

#### DNS Configuration

We configured the client to use DHCP but manually set the DNS to point to our DC:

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

Before joining the domain, we verified connectivity:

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

All tests passed

### Joining the Domain

We joined the domain using PowerShell:

```powershell
# Join domain (prompts for credentials and restarts)
Add-Computer -DomainName "grp2_hyps1.lab" -Credential (Get-Credential) -Restart
```

The system automatically restarted after successful domain join.

### Testing Domain User Login

After reboot, we tested logging in with our domain user:

1. On login screen, clicked **Other user**
2. Entered credentials
3. **Login successful**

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

By default, computers are placed in the built-in "Computers" container (not an OU). We moved CLIENT-LAB01 to our custom OU:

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

Group Policy Objects (GPOs) allow centralized management of users and computers. We created three GPOs as required by the lab.

### GPO 1: Password Complexity Policy

We configured a password policy for the domain:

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

We configured time synchronization for all domain computers:

1. Created new GPO named **"NTP Configuration"**
2. Linked to domain
3. Edited GPO:
   - Computer Configuration → Policies → Administrative Templates → System → Windows Time Service → Time Providers
   - Configured:
     - Configure Windows NTP Client: **Enabled**
     - NtpServer: **time.windows.com,0x9**
     - Type: **NTP**

### GPO 3: Allow RDP for Students

We enabled Remote Desktop access for the Students group:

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
<summary><h2>Final Configuration Summary</h2></summary>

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

</details>

<details>
<summary><h1>Tips, Troubleshooting & FAQ</h1></summary>

<details>
<summary><h2>How can I manage the windows server ?</h2></summary>

This is the win-serv machine :

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/32-1.png)

When you log in, you should see this dashboard which is usefull to configure and manage everything :

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/32-2.png)

You can acces a lot of tools using the `Tools` button :

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/32-3.png)

In the `Active Directory Users and Computers` tool. You can see our windows client machine :

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/32-16.png)

</details>

<details>
<summary><h2>How to add an OU (organizational Unit) ?</h2></summary>

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/32-14.png)

</details>

<details>
<summary><h2>How to add a user ?</h2></summary>

With the `Active Directory Users and Computers` tool. You can see all of the users :

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/32-4.png)

To create a new one, you can do this :

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/32-5.png)

Then you enter the user informations :

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/32-6.png)

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/32-7.png)

You can see the user has been added successfully :

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/32-8.png)

</details>

<details>
<summary><h2>How can I add a user to a group ?</h2></summary>

You can see in the Groups OU (Organizational Units) that we already have a `Students` group :

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/32-9.png)

To add a user to this group, you should go in the Users OU, then, right click on the user and select `Add to a group...`

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/32-10.png)

Then you can enter the object name (the `Students` group) :

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/32-11.png)

You can see that the user was successfully added to the group :

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/32-12.png)

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/32-13.png)

</details>

<details>
<summary><h2>How to create a new group ?</h2></summary>

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/32-15.png)

</details>

<details>
<summary><h2>How to manage Group Policy ?</h2></summary>

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/32-17.png)

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/32-18.png)

Here, i'm gonna create a `test` group policy. You can go to security settings > account policies and change settings about passwords and accounts.

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/32-19.png)

This is an exemple of password policy :

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/32-20.png)

</details>

<details>
<summary><h2>Lab questions</h2></summary>

### 1. What does the acronym "FSMO" stand for? Briefly explain the associated concept.

FSMO stands for **Flexible Single Master Operations**

Active Directory typically uses a multi-master model where any Domain Controller (DC) can make changes.
However, for certain critical tasks where conflicts would be disastrous, a single DC is designated as the "Master" to handle that specific role. There are five FSMO roles (such as Schema Master or PDC Emulator) distributed across the forest and domain.

### 2. What is a GPO? What is it for?

GPO stands for **Group Policy Object**

It is a collection of settings that allow administrators to centrally manage and enforce configurations for users and computers in an AD.

GPOs are used to automate security settings (like password complexity), deploy software, or restrict user actions (like allowing RDP access for specific groups)

### 3. In User Groups, what is the difference between a Security Group and a Distribution Group? What are the possible scopes and their meanings?

- **Security Group:** Used to assign permissions to shared resources (files, printers, or RDP access) and can also be used as email distribution lists.
    
- **Distribution Group:** Used strictly for email distribution lists; they cannot be used to assign security permissions to resources.

</details>

<details>
<summary><h2>How to add a DC (Domain Controller)?</h2></summary>

Adding a second Domain Controller is essential for redundancy. Here are the key requirements to ensure a successful integration:

* **Static IP Requirement**: A Domain Controller must always have a **Static IP address**. Using DHCP for a DC is not supported as it would cause DNS resolution failures for the rest of the domain.
* **Role Installation**: Before promoting the server, you must install the **Active Directory Domain Services (AD DS)** role along with the necessary management tools via Server Manager or PowerShell.
* **DNS Configuration for Joining**: When joining an existing domain, the new server's network adapter **must** point to the existing DC as its primary DNS server. This allows the new server to locate the domain's SRV records and contact the existing forest.
* **Version Constraints (Functional Levels)**: To add a new DC, its Windows Server version must be **equal to or higher** than the current **Forest Functional Level (FFL)**. For example, if your forest is set to a "Windows Server 2025" functional level, you cannot add a DC running Windows Server 2022. However, you can always add a newer version to an older forest.

server manager > manage > add roles and features.

**Pro-Tip**: After the promotion, remember to change the DNS settings of the new DC so it points to itself (127.0.0.1) as the primary DNS and the other DC as secondary for optimal resolution.

</details>

</details>