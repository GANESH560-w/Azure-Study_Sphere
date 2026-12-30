
# Azure VM Disks – OS Disk, Data Disk and Managed Disk

## 1. What is an Azure VM Disk?

An Azure VM disk is storage used by a virtual machine to store its operating system, applications, files and business data.

**मराठी:** Azure VM Disk म्हणजे Virtual Machine मध्ये Operating System, Applications आणि Data साठवण्यासाठी वापरले जाणारे storage.

Azure VM mainly uses:

1. OS Disk
2. Data Disk
3. Temporary Disk

---

## 2. OS Disk (Operating System Disk)

### What is an OS Disk?

The OS Disk contains the operating system files required to boot and run the virtual machine.

Examples:
- Windows Server 2022
- Windows Server 2025
- Ubuntu Linux
- Red Hat Enterprise Linux

### Important points

- Every VM has one OS disk.
- It contains boot and operating system files.
- It is created when the VM is deployed.
- It can be configured with supported disk sizes and performance tiers.
- It persists when the VM is stopped or deallocated.

**मराठी:** OS Disk मध्ये Windows किंवा Linux Operating System असते. VM सुरू होण्यासाठी OS Disk आवश्यक असते.

### Example

Client requirement:
- Windows Server 2022
- OS Disk: 128 GB
- VM Size: Standard_D4as_v5

The OS disk stores Windows Server operating system files.

---

## 3. Data Disk

### What is a Data Disk?

A Data Disk is an additional disk attached to a VM to store application files, databases, logs and business data.

### Common uses

- SQL Server database files
- Application data
- Website files
- Backup staging data
- Log files
- Shared business data

### Important points

- A VM can have multiple data disks.
- Data disks can be attached or detached.
- Disk capacity depends on the selected disk SKU and VM limits.
- Data disks are separate from the OS disk.
- They can be used to expand storage without changing the OS disk.

**मराठी:** Data Disk मध्ये Database, Application Files, Logs आणि इतर Business Data ठेवता येतो.

### Example

A client requires a Windows Server with:

| Disk | Size | Purpose |
|---|---:|---|
| OS Disk | 128 GB | Windows Server |
| Data Disk 1 | 256 GB | Application data |
| Data Disk 2 | 512 GB | SQL database |

Total provisioned disk capacity = 896 GB.

---

## 4. Temporary Disk

### What is a Temporary Disk?

A Temporary Disk provides short-term storage for temporary files, page files or swap files.

Important points:
- It is not intended for permanent business data.
- Data can be lost during certain VM maintenance, redeployment or other operations.
- Its availability and characteristics depend on the VM size.
- It is not a replacement for a managed data disk.

**मराठी:** Temporary Disk हा तात्पुरत्या files साठी असतो. महत्त्वाचा Data येथे कायमस्वरूपी ठेवू नये.

---

## 5. What is an Azure Managed Disk?

### Definition

Azure Managed Disks are block-level storage volumes managed by Azure and used with Azure Virtual Machines.

Azure manages the underlying storage infrastructure, while you configure the disk size, type and other supported settings.

### Features

- Azure-managed storage infrastructure.
- Supports OS and data disks.
- Different performance and cost options.
- Supports snapshots.
- Supports encryption.
- Integrates with Azure Backup.
- Supports disk resizing, subject to Azure limitations.

**मराठी:** Managed Disk म्हणजे Azure कडून manage केले जाणारे storage. Storage infrastructure Azure manage करते आणि आपण disk size, type आणि configuration निवडतो.

### Managed Disk vs Unmanaged Disk

| Managed Disk | Unmanaged Disk |
|---|---|
| Azure manages storage infrastructure | Customer manages storage account |
| Easier storage management | More manual management |
| Recommended for modern VM deployments | Legacy storage model |
| Supports Azure disk management features | Uses storage account-based VHDs |

**Interview point:** Managed Disks are the recommended storage option for most modern Azure VM deployments.

---

## 6. Types of Azure Managed Disks

| Disk Type | Performance | Common Usage |
|---|---|---|
| Standard HDD | Low | Basic workloads and backups |
| Standard SSD | Moderate | Web servers and development |
| Premium SSD | High | Production applications |
| Premium SSD v2 | Configurable high performance | Performance-sensitive workloads |
| Ultra Disk | Very high | I/O-intensive databases |

### How to select a disk?

- Standard HDD: When low cost is the priority and performance requirements are limited.
- Standard SSD: For moderate workloads.
- Premium SSD: For production workloads requiring better performance.
- Premium SSD v2: For workloads requiring independently configurable performance.
- Ultra Disk: For demanding workloads requiring very high IOPS and throughput.

**Note:** Availability and supported features depend on the Azure region, VM size and workload configuration.

---

## 7. What are IOPS and Throughput?

### IOPS

IOPS means Input/Output Operations Per Second.

It indicates how many read and write operations a disk can perform per second.

Example:
- Database workload
- Multiple small read/write operations

### Throughput

Throughput measures how much data can be transferred per second.

It is commonly measured in MB/s.

Example:
- Large file transfers
- Database backups
- Large sequential read/write operations

**मराठी:**
- IOPS म्हणजे एका सेकंदात किती Read/Write Operations होतात.
- Throughput म्हणजे एका सेकंदात किती Data Transfer होतो.

---

## 8. Practical: Create and Attach a Data Disk

### Objective

Create an additional managed data disk and attach it to a Windows Azure VM.

### Azure Portal Steps

1. Open Azure Portal.
2. Search for Virtual Machines.
3. Select your Windows VM.
4. Open Disks from the left-side menu.
5. Under Data disks, select Create and attach a new disk.
6. Enter the disk name.
7. Select the required disk size.
8. Select the disk type, such as Standard SSD or Premium SSD.
9. Configure other required settings.
10. Select Save.

### Initialize the Disk Inside Windows

After attaching the disk:

1. Connect to the Windows VM using approved RDP or Bastion access.
2. Open Server Manager.
3. Select Tools → Computer Management.
4. Open Disk Management.
5. Locate the new disk.
6. If it is Offline, bring it Online.
7. Initialize the disk using the appropriate partition style.
8. Create a New Simple Volume.
9. Assign a drive letter.
10. Format it using NTFS if appropriate.

Example:

| Disk | Drive Letter | Purpose |
|---|---|---|
| OS Disk | C: | Windows |
| Data Disk 1 | D: | Application data |
| Data Disk 2 | E: | Database |

**Important:** Verify the correct disk before initializing or formatting. Formatting can destroy existing data. Follow the approved production change process.

---

## 9. Practical: Check Disk Information Using PowerShell

Run these commands inside a Windows VM.

### Check all disks

```powershell
Get-Disk
```

### Check volumes

```powershell
Get-Volume
```

### Check partitions

```powershell
Get-Partition
```

### Check disk size and free space

```powershell
Get-Volume |
Select-Object DriveLetter, FileSystemLabel,
@{Name="SizeGB";Expression={[math]::Round($_.Size/1GB,2)}},
@{Name="FreeGB";Expression={[math]::Round($_.SizeRemaining/1GB,2)}}
```

### Check physical disk information

```powershell
Get-PhysicalDisk
```

These commands are for information checking and do not intentionally modify disk configuration.

---

## 10. Azure Disk Snapshot

### What is a Snapshot?

A snapshot is a point-in-time copy of a managed disk.

It can be used for:
- Disk recovery scenarios
- Creating another disk from a snapshot
- Testing and migration workflows

Important:
- A snapshot is not a complete replacement for a backup strategy.
- Consider application consistency and data consistency.
- Snapshots incur storage charges.

**मराठी:** Snapshot म्हणजे Disk ची विशिष्ट वेळेची copy. Recovery आणि नवीन disk तयार करण्यासाठी त्याचा उपयोग होऊ शकतो.

---

## 11. Azure Backup vs Disk Snapshot

| Azure Backup | Disk Snapshot |
|---|---|
| Backup and recovery service | Point-in-time disk copy |
| Supports backup policies and retention | Snapshot lifecycle must be managed |
| Supports recovery workflows | Useful for disk-level recovery scenarios |
| Supports VM backup scenarios | Does not automatically provide a full VM backup strategy |

---

## 12. Client Production Scenario

### Client Requirement

A client wants a Windows Server for a business application.

Requirements:

- Windows Server 2022
- OS Disk: 128 GB
- Application Data: 256 GB
- Database Data: 512 GB
- Production environment
- Backup required

### Proposed Disk Configuration

| Disk | Size | Type | Purpose |
|---|---:|---|---|
| OS Disk | 128 GB | Premium SSD | Windows Server |
| Data Disk 1 | 256 GB | Premium SSD | Application |
| Data Disk 2 | 512 GB | Premium SSD | Database |

Total provisioned disk capacity: 896 GB.

### Before Deployment

1. Confirm disk capacity with the client.
2. Review IOPS and throughput requirements.
3. Confirm the required disk type.
4. Check VM disk limits.
5. Estimate monthly storage costs.
6. Configure backup and retention.
7. Obtain production approval.

---

## 13. Interview Questions

### Q1. What is an OS Disk?

An OS Disk stores the operating system files required to boot and run a VM.

### Q2. What is a Data Disk?

A Data Disk provides additional storage for applications, databases and business data.

### Q3. What is a Managed Disk?

A Managed Disk is Azure-managed block storage used by Azure Virtual Machines.

### Q4. What is the difference between OS Disk and Data Disk?

OS Disk contains the operating system, while Data Disk stores additional application and business data.

### Q5. What is IOPS?

IOPS means Input/Output Operations Per Second. It measures the number of disk read/write operations per second.

### Q6. What is disk throughput?

It measures the amount of data transferred per second, generally in MB/s.

### Q7. Can we increase an Azure Managed Disk size?

Yes. Supported managed disks can be resized, subject to Azure disk and VM limitations. Plan the operation carefully, especially for production systems.

### Q8. What is a disk snapshot?

A snapshot is a point-in-time copy of a managed disk.

### Q9. What happens to managed disks when a VM is deallocated?

Managed disks normally remain allocated and continue to incur storage charges.

### Q10. Can we attach multiple data disks to one VM?

Yes. The number and size of supported disks depend on the VM size and Azure limits.

---

## 14. Official Microsoft Documentation

- [Azure Managed Disks](https://learn.microsoft.com/azure/virtual-machines/managed-disks-overview)
- [Azure Disk Types](https://learn.microsoft.com/azure/virtual-machines/disks-types)
- [Attach a Data Disk to a Windows VM](https://learn.microsoft.com/azure/virtual-machines/windows/attach-disk-portal)
- [Azure Disk Snapshots](https://learn.microsoft.com/azure/virtual-machines/snapshot-copy-managed-disk)
- [Azure Backup](https://learn.microsoft.com/azure/backup/)

**Teacher's Final Tip:** For AZ-104 and Cloud Engineer interviews, understand OS Disk, Data Disk, Managed Disk, Disk Types, IOPS, Throughput, Snapshots and Backup. Practise attaching and initializing a data disk in a test VM before attempting production changes.
