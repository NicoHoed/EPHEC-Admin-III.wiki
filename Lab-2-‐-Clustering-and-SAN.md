BEN LHAJ Rayane\
EL MAZANI Mohamed Mokhtar\
HOEDENAEKEN Nicolas\
ZEBIRI Saâd

<details>
<summary><h2>Overview</h2></summary>

This lab focused on setting up a Proxmox cluster with two hypervisors and configuring shared storage using iSCSI and LVM. The goal was to enable live VM migration between nodes and ensure high availability across the infrastructure.

</details>

<details>
<summary><h2>Initial Setup</h2></summary>

### Creating the Second Hypervisor

We began by installing a second Proxmox hypervisor `hyp0202` following the same installation procedure as the first hypervisor from Lab 1.

### Creating the Second Virtual Machine

Following the same process from the first lab, we created a second Debian VM on the hypervisor (the one we have just created).

</details>

<details>
<summary><h2>Initial Mistake and Resolution</h2></summary>

Due to insufficient preparation and not fully reading the lab instructions, we made a critical mistake: we created the second VM on the second hypervisor `hyp0202` instead of keeping it on the first one `hyp0201` :/

![alt](https://github.com/NicoHoed/Admin-III/blob/main/doc/schemaErreur-1.png)

When attempting to join the second hypervisor to the cluster, we encountered the following error:

![error-cluster-join](https://github.com/NicoHoed/Admin-III/blob/main/doc/Pasted%20image%2020251102212341.png)

> `* this host already contains virtual guests`
> 
> Proxmox does not allow a hypervisor with existing virtual machines to join a cluster. The cluster join process requires a clean hypervisor.

We deleted the VM from `hyp0202` and successfully joined the hypervisor to the cluster on the second attempt.

![cluster-join-success](https://github.com/NicoHoed/Admin-III/blob/main/doc/Pasted%20image%2020251102212915.png)

### VM Deployment

After successfully creating the cluster, we deployed a second VM on `hyp0201` (the first hypervisor) for testing and validation purposes. This setup allowed us to test live migration between nodes.

![vm-deployment](https://github.com/NicoHoed/Admin-III/blob/main/doc/Pasted%20image%2020251102214536.png)

![alt](https://github.com/NicoHoed/Admin-III/blob/main/doc/SchemaCorrect-1.png)

</details>

<details>
<summary><h2>Network Configuration</h2></summary>

### Bridge Setup

Both hypervisors were configured with three dedicated network bridges:

**SAN Bridge** (MTU 9000): For high-speed storage communication
   - `hyp0201`: `10.250.0.2/24`
   - `hyp0202`: `10.250.0.102/24`

**Migration Bridge**: Dedicated network for VM live migration
   - `hyp0201`: `10.250.1.2/24`
   - `hyp0202`: `10.250.1.102/24`

**VM Network Bridge**: VLAN-aware bridge for virtual machine traffic (no IP)

</details>

<details>
<summary><h2>Cluster Configuration</h2></summary>

We created a cluster on the first hypervisor (`hyp0201`) using the migration bridge as the cluster network interface.

### Joining the Second Node

After obtaining the cluster join information from hyp0201, we successfully joined `hyp0202` to the cluster. Both nodes were then visible and operational within the Proxmox cluster interface.

### Migration Settings

We configured the cluster migration settings to use the dedicated migration bridge, ensuring that VM migration traffic does not interfere with management or storage operations.

![migration-settings](https://github.com/NicoHoed/Admin-III/blob/main/doc/Screenshot%202025-11-03%20at%2010.04.13.png)

</details>

<details>
<summary><h2>Storage Configuration</h2></summary>

### iSCSI Connection

We added the iSCSI storage target to the cluster with the following configuration:

![iscsi-config](https://github.com/NicoHoed/Admin-III/blob/main/doc/Screenshot%202025-11-03%20at%2010.08.52.png)

### LVM Storage

We created an LVM storage layer on top of the iSCSI target:

![lvm-config](https://github.com/NicoHoed/Admin-III/blob/main/doc/Screenshot%202025-11-03%20at%2010.11.07.png)

</details>

<details>
<summary><h2>Validation and Testing</h2></summary>

### Network Connectivity Test

We verified network connectivity from one of the VMs with the ping command:

![ping-test](https://github.com/NicoHoed/Admin-III/blob/main/doc/Screenshot%202025-11-03%20at%2010.14.07.png)

### Live VM Migration

We performed a live migration of a VM from `hyp0201` to `hyp0202`:

![alt](https://github.com/NicoHoed/Admin-III/blob/main/doc/schemaBase-1.png)
![alt](https://github.com/NicoHoed/Admin-III/blob/main/doc/schemaMigration-1.png)

![migration-start](https://github.com/NicoHoed/Admin-III/blob/main/doc/Screenshot%202025-11-03%20at%2010.14.50.png)

![migration-process](https://github.com/NicoHoed/Admin-III/blob/main/doc/Screenshot%202025-11-03%20at%2010.15.29.png)

![migration-complete](https://github.com/NicoHoed/Admin-III/blob/main/doc/Screenshot%202025-11-03%20at%2010.16.45.png)

### Migration Results

During and after the migration, we monitored connectivity by running a ping test with 90 packets:

![migration-results](https://github.com/NicoHoed/Admin-III/blob/main/doc/Screenshot%202025-11-03%20at%2010.17.49.png)

> - Total packets sent: `90`
> - Packets lost: `3`
> - Packet loss rate: `3.33%`
> - Migration status: `Successful`

**The minimal packet loss (3%) during migration demonstrates that live VM migration was successful. The brief connectivity interruption is expected and acceptable for production environments, confirming that the cluster and migration network were properly configured.**

### Post-Migration Verification

After the migration completed:
- The VM was confirmed to be running on `hyp0202`
- Network connectivity was restored immediately

The clustering and SAN configuration has been successfully completed.
</details>

<details>
<summary><h1>Tips, Troubleshooting & FAQ</h1></summary>

<details>
<summary><h2>How to add a SAN to the Network ?</h2></summary>

To enable high availability and shared storage, we must configure a storage stack using **iSCSI** and **LVM**.

**In the Proxmox GUI, go to `Datacenter > Storage > Add > iSCSI` :**

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/2-1.png)

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/2-2.png)

- iSCSI is a protocol that connects servers to storage resources over a TCP/IP network, providing low-level block access to remote disks.
- It allows multiple hypervisors to treat a networked Logical Unit Number (LUN) as if it were a locally attached physical drive. 
- This shared access is the foundation of our cluster, enabling virtual machines to move between physical hosts without moving their data.
   

**Add a new LVM volume via `Datacenter > Storage > Add > LVM`:**

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/2-3.png)

- LVM manage storage partitions and create virtual disks for our machines.

> It's like NTFS, FAT32 or ext4... (it's a File System = FS)

- By layering LVM on top of our iSCSI connection and marking it as "shared," both Proxmox nodes gain the ability to manage the same storage volume simultaneously

Use the iSCSI disk as the base storage :

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/2-4.png)

**Check the "Shared" box** to allow both nodes to access the disks simultaneously :

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/2-5.png)

**The SAN is now fully functional and visible: our infrastructure successfully integrates both the iSCSI raw block storage and the LVM layer acting as the management system on top**

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/2-6.png)
</details>

<details>
<summary><h2>How to migrate a VM ?</h2></summary>

If you want to migrate a VM like this :

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/2-7.png)

Before initiating any migration, you must ensure that all local resources, such as mounted ISOs (CD/DVD drives) or local hardware passthrough, are detached from the VM.

- Live Migration (VM is ON): This mode allows for maximum flexibility. You can migrate a VM between different storage types and filesystems while the machine is running.
- Offline Migration (VM is OFF): This mode is more restrictive regarding storage. Typically, you cannot migrate a VM between different filesystem types (such as ZFS to LVM) if the machine is powered down; the storage types must be compatible for the move to succeed.

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/2-8.png)

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/2-9.png)

The duration of the migration depends on where the virtual disk is located:

If the VM's disk is stored locally, Proxmox must transfer the entire disk content over the network. This results in a noticeable but brief connection loss, typically around 3 seconds (or roughly a 3% packet loss in testing [check the results here](https://github.com/NicoHoed/EPHEC-Admin-III/wiki/Lab-2-%E2%80%90-Clustering-and-SAN#validation-and-testing)).

If the VM's disk is already located on the SAN (LVM), the process is much faster. Since both hypervisors can see the disk, Proxmox only needs to transfer the RAM and CPU registers. This results in near-zero downtime, often as low as 0.01s, making the transition virtually invisible to users.

</details>

<details>
<summary><h2>How to create/join a cluster ?</h2></summary>

First, you need 2 hypervisors, the one that will join the cluster cannot have VMs on it (see: top of the page)

Then you can go to Datacenter > Cluster > create cluster. You can go to `join information` and copy the key.

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/c-1.png)

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/c-2.png)

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/c-3.png)

![alt](https://github.com/NicoHoed/EPHEC-Admin-III/blob/main/doc/c-4.png)

On the second hypervisor (the one that is joining), go to Datacenter > Cluster > Join Cluster
Paste the key and enter the root password of the first node.

</details>
</details>