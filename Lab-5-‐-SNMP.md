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

*ps : met la photo de la fenêtre "Create: Virtual Machine" onglet General avec VM ID 104 (image 16)*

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

*ps : met la photo de la confirmation de création VM avec les specs (image 15)*

*ps : met la photo de l'interface Proxmox avec l'ISO Debian 13 (image 14)*

### B. Debian 13 Installation

*ps : met la photo de l'installation Debian hostname/users (image 12)*

### C. Docker and LibreNMS Installation

We installed Docker and deployed LibreNMS using docker-compose:
```bash
apt update && apt install -y docker.io docker-compose
mkdir -p /opt/librenms-docker
cd /opt/librenms-docker
```

*ps : met la photo du fichier docker-compose.yml dans le terminal (image 13)*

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

*ps : met la photo de la page "Create Admin User" de LibreNMS (partie haute image 11)*

*ps : met la photo du dashboard LibreNMS (image 10)*

</details>

<details>
<summary><h2>Part 2: SNMP Configuration on Proxmox</h2></summary>

### A. SNMP Agent Installation

On each Proxmox hypervisor (hyps0201 and hyps0202), we installed and configured the SNMP agent:

*ps : met la photo du terminal SSH avec les commandes SNMP (partie basse image 11)*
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

*ps : met la photo de la page "Add Device" avec IP 172.31.80.2, SNMPv2c, community public (image 8)*

### C. Verification

Both servers appear with status **UP**:

*ps : met la photo de la liste des devices LibreNMS avec hyps0201 et hyps0202 (image 6)*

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

*ps : met la photo Wireshark montrant la liste des paquets SNMP get-response/getBulkRequest (image 3)*

**Capture 2: SNMP packet detail**

*ps : met la photo du détail Wireshark avec community "public" visible en clair et les OIDs (image 1)*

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