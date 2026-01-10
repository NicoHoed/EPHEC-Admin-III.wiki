BEN LHAJ Rayane\
EL MAZANI Mohamed Mokhtar\
HOEDENAEKEN Nicolas\
ZEBIRI Saâd

<details>
<summary><h2>Initial Access</h2></summary>

We connected to the jump server via RDP at `193.190.65.82:33891` using credentials `stu02/Test1234!`.  
We accepted the security certificate and immediately changed the default password.

</details>

<details>
<summary><h2>PfSense Firewall Installation</h2></summary>

### Initial Setup

We accessed `https://hyp-01.lab.ephec-ti.be` and started the VM `fwns0201`.  
Before installation, we noted the MAC address of the interface attached to **stuWan** from the Hardware tab.

### Installation Process

We launched the pfSense installer from the Console tab and used **Shift + U** and arrow keys to navigate through the NetGate installer menus.

During installation, we configured the WAN interface:

- Selected the interface matching the stuWan MAC address
- Set static IP: `172.31.90.2/24`
- Gateway: `172.31.90.254`
- DNS: `172.31.90.254`

⚠️ **Critical Issue**: We initially configured the gateway as `192.31.90.254` instead of `172.31.90.254`, which caused connectivity failures later.

We did NOT configure the LAN interface during installation.

### Post-Installation Interface Assignment

After reboot, we assigned interfaces through the CLI:

- **WAN**: Interface attached to stuWan  
- **LAN**: Interface attached to stuMgm → IP `172.31.80.202/24`  
- **OPT1**: Remaining interface

We made sure **NOT** to enable DHCP on any interface during CLI configuration.

![1](https://github.com/NicoHoed/Admin-III/blob/main/doc/Capture_decran_2025-09-29_160525.png)

</details>

<details>
<summary><h2>PfSense GUI Configuration</h2></summary>

### Access and Initial Config

We accessed the pfSense web interface at `https://172.31.80.202` using default credentials `admin/pfsense`.  
The XRDP password remained the default throughout.

We renamed the interfaces for clarity:

- LAN → **MGM** (Management)
- OPT1 → **VMNet**

### VLAN Configuration

We created a VLAN interface:

- Parent: VMNet (OPT1)
- VLAN Tag: `20` (GID0 = 20 for group 2)
- This became interface OPT2

We configured OPT2:

- Enabled the interface
- IP: `10.2.0.1/24`

### Firewall Rules

We created an allow any/any rule on the OPT2 interface to permit VM traffic.

### DHCP Server

We enabled DHCP on OPT2:

- Range: `10.2.0.100` to `10.2.0.200`

### Connectivity Testing

We tested connectivity from pfSense:

1. **First attempt failed** - ping to `1.1.1.1` and `www.google.com` didn't work  
2. We discovered the gateway was set to `192.31.90.254` instead of `172.31.90.254`  
3. After correcting to `172.31.90.254`, both pings succeeded

**pfSense configuration was complete.**

![2](https://github.com/NicoHoed/Admin-III/blob/main/doc/Screenshot%202025-10-23%20at%2017.42.08.png)

</details>

<details>
<summary><h2>Proxmox Installation</h2></summary>

### VM Setup

We started VM `hyp0201` from `https://hyp-01.lab.ephec-ti.be` and selected the graphical installation option.

### Installation Configuration

We selected the **8GB disk** for the system installation.

We configured the network settings:

- Identified the correct interface by checking MAC address in Hardware tab (stuMgm interface)
- Hostname: `hyps0201.lab.ephec-ti.be`
- IP: `172.31.80.2/24`
- Gateway: `172.31.80.254`
- DNS: `172.31.80.254`

We set the root password (used our "AC" password) and provided an email address for the administrator account.

We ignored the low disk space warning during installation.

</details>

<details>
<summary><h2>Proxmox Configuration</h2></summary>

### Initial Access

We accessed Proxmox GUI at `https://172.31.80.2:8006` using `root` and the AC password we set during installation.

### Network Bridge

We created a Linux Bridge named `vmnets`:

- No IP address assigned
- VLAN aware: enabled
- Bridge port: interface connected to stuVmNet (verified MAC address)
- Applied configuration changes

### ZFS Storage

We created a ZFS pool in RAID 1 (Mirror) using the two available disks (not the 8GB system disk).

![3](https://github.com/NicoHoed/Admin-III/blob/main/doc/Capture_decran_2025-10-20_160113.png)

### ISO Download

We downloaded the Debian netinstall ISO to the local storage:

https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-13.1.0-amd64-netinst.iso

![4](https://github.com/NicoHoed/Admin-III/blob/main/doc/Capture_decran_2025-10-20_160341.png)

</details>

<details>
<summary><h2>Validation</h2></summary>

### VLAN Testing

We created a VLAN interface on Proxmox for testing:

- Name: `vmnets.20` (automatically set parent and VLAN tag)
- IP: `10.2.0.253/24`
- Applied configuration

![5](https://github.com/NicoHoed/Admin-III/blob/main/doc/Capture_decran_2025-10-20_160809.png)

![5-2](https://github.com/NicoHoed/Admin-III/blob/main/doc/Capture_decran_2025-10-20_160903.png)

From the Proxmox shell, we successfully pinged pfSense at `10.2.0.1`, confirming VLAN connectivity.

### Test VM Deployment

We created a test VM with these specifications:

- OS: Debian ISO  
- Disk: 8GB, VirtIO Block, on ZFS storage  
- Network: Bridge `vmnets`, VLAN tag `20`, firewall disabled

![6](https://github.com/NicoHoed/Admin-III/blob/main/doc/Capture_decran_2025-10-20_161316.png)

We installed Debian on the VM.  
The VM automatically received an IP via DHCP in the `10.2.0.x` range and had full internet connectivity.

![7](https://github.com/NicoHoed/Admin-III/blob/main/doc/Capture_decran_2025-10-20_161410.png)

![8](https://github.com/NicoHoed/Admin-III/blob/main/doc/Capture_decran_2025-10-20_163615.png)

</details>

<details>
<summary><h1>Tips, Troubleshooting & FAQ</h1></summary>

The infrastructure is not directly accessible from the outside. You must go through a Jump server to access the management subnet. If you are working from home, you must first connect via the VDI

**How to connect to our infrastructure:**

We use RDP (Remote Desktop Protocol) for the connection.

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/1-1.png)

- **Computer:** `193.190.65.82:33891`
- **Username:** `stu02`

Next, you will reach the Xrdp login screen:

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/1-2.png)

- **Username:** `stu02`
- **Password:** `*****`

You will then enter your machine environment running xfce.

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/1-3.png)

You can then open a web browser.
Navigate to `https://hyp-01.lab.ephec-ti.be`

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/1-4.png)

- **Username:** `stu02`    
- **Password:** `*****`

You will be able to see the different available hypervisors.

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/1-5.png)

Our specific infrastructure is located on hyp-01:

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/1-6.png)

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/indications.png)

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/1-7.png)

Enter the address `https://172.31.80.2:8006` in a new browser tab.

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/1-8.png)

- **Username:** `root`
- **Password:** `*****`

This is our machine 4021 (hyps0201), which is one of our hypervisor:

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/1-9.png)

</details>