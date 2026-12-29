# Forensic Workstation Setup

> ⚠️ DRAFT — This procedure has not been validated in a live environment. Test it end-to-end before relying on it during an incident.

Once isolation, disk imaging, and memory imaging are complete, the collected evidence must be analysed on a dedicated workstation. This page covers two approaches: an Azure-based forensic VM (suitable for routine incidents) and an off-domain air-gapped laptop (required for high-severity incidents). Choose based on the severity and nature of the compromise.

## Which approach to use

| Factor | Azure forensic VM | Off-domain air-gapped laptop |
| --- | --- | --- |
| Best for | Routine incidents, commodity malware, single-VM compromise | APT, nation-state, insider threat, suspected subscription compromise |
| Evidence stays in cloud | Yes — no data leaves Azure | No — VHDs downloaded to local machine |
| Attacker can reach it | Yes — if subscription is compromised | No — fully isolated from Azure |
| Setup speed | Fast — disk attachment, no download | Slow — large VHD/memory image downloads |
| Hardware requirements | None — spin up a powerful VM | Need a capable local machine with storage |
| Compliance / data sovereignty | Evidence stays in Azure region | Evidence leaves Azure — check your policies |

> ⚠️ SECURITY REVIEW — If the attacker may have compromised the Azure subscription itself (Azure AD accounts, RBAC roles, management plane access), do not use an Azure forensic VM. The attacker could access, monitor, or tamper with your analysis. Use the off-domain approach.

## Option A — Azure forensic workstation

This approach keeps all evidence within Azure. The forensic VM is created in the same subscription (or ideally a separate, clean subscription) and the evidence disks are attached directly.

### Create the forensic VM

1. Go to Virtual Machines in the Azure portal and click “+ Create”
2. Choose the OS and tools your team is most familiar with (Ubuntu with SIFT, REMnux, or a Windows VM with forensic tooling)
3. Size the VM generously — forensic tools are resource-intensive. Recommended minimum: 16 GB RAM, 4 vCPUs, premium SSD
4. Do not assign a public IP — use Azure Bastion or Serial Console for access
5. Place the VM in a dedicated forensic VNet with no peering to production networks
6. Apply an NSG that denies all inbound and outbound traffic except Bastion
7. Screenshot the VM configuration and NSG rules

> ⚠️ SECURITY REVIEW — The forensic VM should be in a separate resource group (or ideally a separate subscription) from the compromised system. Apply a CanNotDelete resource lock. Restrict RBAC to named forensic investigators only. Enable Azure AD audit logging on the resource group.

### Create disks from snapshots

1. Go to the Azure portal and search for “Snapshots”
2. Find the snapshot of the compromised machine and click on it
3. Click “+ Create disk” at the top
4. Name the disk descriptively (e.g. `Compromised-Server-1-Analysis-Disk`)
5. Click “Review + create”, then “Create”
6. Repeat for every snapshot taken during the disk imaging phase
7. Screenshot each disk creation confirmation

### Attach evidence disks

1. Go to the forensic VM’s Settings → Disks
2. Click “Attach existing disks”
3. Select the disk created from the compromised system snapshot
4. Select the disk containing the memory image
5. Click “Apply”
6. Screenshot the attached disk list

### Mount evidence disks read-only

Connect to the forensic VM via Bastion or Serial Console.

Verify attached disks:

```
lsblk
```

The snapshot disk will typically appear as `sdc` with partitions (`sdc1`, `sdc14`, `sdc15`). The memory image disk will appear as `sdd`.

> ⚠️ DANGER — Always mount evidence disks with `ro,noexec,nosuid,nodev` flags. The compromised disk may contain malware that auto-executes on mount via systemd units, cron jobs, udev rules, or setuid binaries. The `-o ro` flag alone is not sufficient — `noexec` prevents binary execution, `nosuid` prevents setuid privilege escalation, and `nodev` prevents device file creation.

Mount the compromised system disk:

```
sudo mkdir /mnt/forensic-disk-sdc1
sudo mount -o ro,noexec,nosuid,nodev /dev/sdc1 /mnt/forensic-disk-sdc1
```

Mount the memory image disk:

```
sudo mkdir /mnt/mem-image-disk
sudo mount -o ro,noexec,nosuid,nodev /dev/sdd /mnt/mem-image-disk
```

Verify the mounts:

```
ls /mnt/forensic-disk-sdc1/var/log/
ls /mnt/mem-image-disk/
```

You should see the compromised system’s filesystem and the `.lime` or `.avml` memory image file.

### Azure workstation checklist

- [ ] Create forensic VM (no public IP, Bastion access, dedicated VNet)
- [ ] Restrict RBAC to forensic team only
- [ ] Apply resource lock on forensic VM and evidence disks
- [ ] Create managed disks from all snapshots
- [ ] Attach evidence disks and memory image disk to forensic VM
- [ ] Mount all evidence disks with ro,noexec,nosuid,nodev
- [ ] Verify mounts show expected filesystem and memory image
- [ ] Screenshot all configuration steps

## Option B — Off-domain air-gapped laptop

This approach is required for high-severity incidents where the Azure subscription itself may be compromised. All evidence is downloaded from Azure, then analysed on a machine with no network connection to the suspect environment.

### Prepare the laptop

The full off-domain forensic workstation setup — hardware requirements, OS selection, forensic tool installation, and hardening — is detailed in a separate document: **&#60;insert reference document here>**

> ⚠️ SECURITY REVIEW — The laptop must have no connectivity to Azure, your corporate domain, or any network the attacker could reach. Wi-Fi should be disabled or physically disconnected during analysis. The only data transfer should be the evidence files, via a verified external drive.

### Download evidence from Azure

1. Generate SAS URLs for each snapshot (see the Disk Imaging sub page, Step 3)
2. Download the VHD files using `azcopy` on a separate, clean machine — not the forensic laptop itself
3. Transfer the VHD files and memory images to the forensic laptop via an external drive
4. Hash every file on the external drive and compare against the evidence log hashes before starting analysis

> ⚠️ SECURITY REVIEW — The SAS URL is a bearer token. Download from a clean machine on a trusted network, not over public Wi-Fi or a network the attacker could monitor. Set the shortest practical SAS expiration. Revoke the SAS URL after download by rotating the storage account key if the investigation warrants it.

### Mount evidence on the laptop

Attach the VHD as a loop device:

```
sudo losetup -fP ./snapshot.vhd
sudo lsblk
```

Identify the loop device and its partitions (e.g. `loop0p1`), then mount read-only with hardened flags:

```
sudo mkdir /mnt/evidence
sudo mount -o ro,noexec,nosuid,nodev /dev/loop0p1 /mnt/evidence
```

> ⚠️ DANGER — The same auto-execution risks apply here. Always use `ro,noexec,nosuid,nodev`. On Linux, also consider disabling automount in your desktop environment before attaching any evidence media.

### Analyse the memory image

The memory image (`.lime` or `.avml` format) does not need to be mounted. Point your memory analysis tool at it directly:

```
vol3 -f /path/to/compromised.lime linux.pslist
vol3 -f /path/to/compromised.avml linux.pslist
```

Volatility 3 supports both LiME and AVML formats natively.

### Off-domain checklist

- [ ] Prepare forensic laptop per the referenced document
- [ ] Disable Wi-Fi and all network connectivity on the laptop
- [ ] Download VHDs and memory images from Azure on a separate clean machine
- [ ] Transfer evidence to forensic laptop via external drive
- [ ] Verify all file hashes against evidence log before analysis
- [ ] Mount evidence disks with ro,noexec,nosuid,nodev
- [ ] Disable desktop automount before attaching evidence
- [ ] Analyse memory image directly with Volatility 3 (no mount needed)
- [ ] Document all analysis steps and findings with timestamps

## What comes next

The analysis phase itself — examining logs, filesystem artefacts, memory structures, persistence mechanisms, lateral movement, and exfiltration — is extensive and largely the same as analysing any Linux or Windows system outside of Azure. This guide does not cover analysis techniques. For that, refer to your team’s existing DFIR procedures or dedicated forensic analysis training.
