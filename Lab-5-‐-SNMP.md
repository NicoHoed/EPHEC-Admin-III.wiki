BEN LHAJ Rayane  
EL MAZANI Mohamed Mokhtar  
HOEDENAEKEN Nicolas  
ZEBIRI Saâd

<details>
<summary><h2>Infrastructure</h2></summary>

### 1. Introduction and Objective

This document describes the deployment of a network monitoring infrastructure. The objective is to monitor our Proxmox cluster (hyps0201 and hyps0202) using the LibreNMS application deployed via Docker.

Our infrastructure has been extended with a monitoring server (librenms-srv) hosting LibreNMS. This server actively supervises the health and performance of our two Proxmox hypervisors using the SNMP protocol.

### 2. IP Addressing Plan

| Component | IP Address | Role |
|-----------|------------|------|
| librenms-srv | 10.2.0.55/24 | Monitoring server (VLAN 20) |
| hyps0201 | 172.31.80.2 | Proxmox hypervisor #1 |
| hyps0202 | 172.31.80.102 | Proxmox hypervisor #2 |
| pfSense | 10.2.0.254 | VLAN 20 gateway |

</details>

<details>
<summary><h2>Part 1: LibreNMS Server Deployment</h2></summary>

### A. VM Creation

We created a new Debian 13 VM named `librenms-srv` on our Proxmox cluster.

<img alt="Capture d&#39;écran 2025-12-04 121526" src="https://github.com/user-attachments/assets/130f1082-0247-4d4d-8b72-6130540d4125" />

| Parameter | Value |
|-----------|-------|
| VM ID | 104 |
| Name | DebianMonitor-librenms-srv |
| CPU | 2 cores |
| RAM | 3072 MB |
| Disk | 70 GB (iSCSI-LVM) |
| Network | vmbr0, VLAN tag 20 |
| IP | 10.2.0.55/24 |
| Gateway | 10.2.0.254 |

### B. Debian 13 Installation


<img alt="Capture d&#39;écran 2025-12-04 123129" src="https://github.com/user-attachments/assets/cdaed263-3a07-4066-b6d7-e0062bf3899e" />

### C. Docker and LibreNMS Installation

We installed Docker and deployed LibreNMS using docker-compose:
```bash
apt update && apt install -y docker.io docker-compose
mkdir -p /opt/librenms-docker
cd /opt/librenms-docker
```

<img alt="Capture d&#39;écran 2025-12-04 145636" src="https://github.com/user-attachments/assets/fc0f0b59-af4c-4c4e-b617-3eddcb668e93" />

Configuration in `.env`:
```
TZ=Europe/Brussels
DB_PASSWORD=librenms
LIBRENMS_SNMP_COMMUNITY=public
```



Launch:
```bash
docker-compose up -d
```

### D. Finalization

After starting the containers, we accessed the web interface to create the admin account:

<img alt="Capture d&#39;écran 2025-12-04 150616" src="https://github.com/user-attachments/assets/6df66864-d467-42c6-8ffc-d7895e705d90" />

<img alt="Capture d&#39;écran 2025-12-04 151831" src="https://github.com/user-attachments/assets/b94bf372-792d-455f-a4bb-8354e6035aaf" />

</details>

<details>
<summary><h2>Part 2: SNMP Configuration on Proxmox</h2></summary>

### A. SNMP Agent Installation

On each Proxmox hypervisor (hyps0201 and hyps0202), we installed and configured the SNMP agent:

<img alt="Capture d&#39;écran 2025-12-05 013531" src="https://github.com/user-attachments/assets/4085af68-4e25-4720-9eb2-38176f0f3bdd" />

```bash
# Installation
apt install -y snmpd

# Configuration
cat > /etc/snmp/snmpd.conf << 'EOF'
agentAddress udp:161
rocommunity public
syslocation "Lab EPHEC"
syscontact "admin@lab.local"
EOF

# Restart
systemctl restart snmpd
systemctl enable snmpd
```

### B. Adding Hypervisors to LibreNMS

From the LibreNMS web interface, we added our two hypervisors via **Devices > Add Device**:

<img alt="Capture d&#39;écran 2025-12-04 152703" src="https://github.com/user-attachments/assets/4eecce06-c2e6-4002-a940-952549de8fd9" />


### C. Verification

Both servers appear with status **UP**:

<img width="1320" height="458" alt="Capture d&#39;écran 2025-12-04 153122" src="https://github.com/user-attachments/assets/e3ed090f-22dc-45c5-bb58-0ecc1f8ea04a" />


| Device | IP | OS | Metrics | Uptime |
|--------|-----|-----|---------|--------|
| hyps0201 | 172.31.80.2 | proxmox pve 6.14.8 | 14 | 1h 56m |
| hyps0202 | 172.31.80.102 | proxmox pve 6.14.8 | 10 | 6d 18h |

</details>

<details>
<summary><h2>SNMP Theoretical Synthesis</h2></summary>

### 1. OID and MIB

The **MIB** (Management Information Base) is a database that defines the structure of network equipment information. It contains variable definitions, types, and descriptions.

An **OID** (Object IDentifier) is the unique address of a variable in the MIB. It is a sequence of numbers separated by dots:
- `1.3.6.1.2.1.1.1.0` → sysDescr (system description)
- `1.3.6.1.2.1.1.3.0` → sysUpTime (uptime)

The monitoring server (LibreNMS) stores MIBs to translate OIDs into readable names.

### 2. Community and Authentication

In SNMPv1/v2c, there is no real authentication. The only mechanism is the **Community string**: a shared string between manager and agent, transmitted **in clear text** with each request.

### 3. SNMPv3 Benefits

| Improvement | Description |
|-------------|-------------|
| **Authentication** | Users with password (hash) |
| **Integrity** | Signed requests against MITM attacks |
| **Encryption** | Data unreadable if intercepted |

### 4. SNMP Traps

An **SNMP Trap** is an asynchronous notification sent by the agent to the manager when an event occurs (interface down, critical error, etc.). Unlike polling, the agent initiates the communication for instant alerting.

### 5. Wireshark Analysis

**Capture 1: SNMP traffic between LibreNMS and Proxmox**

<img alt="Capture d&#39;écran 2025-12-04 160124" src="https://github.com/user-attachments/assets/e9195e80-b8c9-406d-8993-fedf8e971d94" />


**Capture 2: SNMP packet detail**

<img alt="Capture d&#39;écran 2025-12-04 160230" src="https://github.com/user-attachments/assets/eed39200-be72-435e-b1dd-01cd05f77558" />


> We can see that SNMPv2c transmits the community string `"public"` **in clear text**, which represents a security risk.

</details>

<details>
<summary><h2>Issues Encountered</h2></summary>

| Problem | Solution |
|---------|----------|
| Insufficient disk space (40 GB) | Recreated VM with 70 GB |
| HTTP 500 error LibreNMS | `chmod -R 777 data/` then restart |
| SSH root denied | `PermitRootLogin yes` in sshd_config |
| VLAN 20 connectivity | Configure pfSense gateway 10.2.0.254 |

</details>

<details>
<summary><h1>Tips, Troubleshooting & FAQ</h1></summary>

<details>
<summary><h2>How to create a vlan for libre NMS ?</h2></summary>

We go to interfaces > VLAN :

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/n1.png)

We create a vlan :

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/n2.png)

We need to assign the interface : Interface > Assignement > Vlan 

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/n4.png)

Configure (set an IP) :

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/n5.png)

Then we must add firewall rules (Firewall > rules). For NMS, we need to allow ICMP and UDP (UDP -> port 161)

In proxmox, go to the `network` menu and add a VLAN
The linux bridge must be VLAN aware

During the LibreNMS VM creation, you can assign this VLAN

</details>
</details>