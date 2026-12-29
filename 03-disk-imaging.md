# Disk Imaging on Azure

> ⚠️ DRAFT — This procedure has not been validated in a live environment. Test it end-to-end in a non-production Azure subscription before relying on it during an incident. Verify every command against your specific OS version and Azure region.

Disk imaging creates a forensically sound copy of the suspect system’s storage for offline analysis. The system must already be isolated (see the Isolating sub page) before this phase begins.

## Before you start

- Confirm the VM is isolated (all NSG rules deny, no private NICs attached)
- Confirm the VM is still running
- Have your evidence log and naming convention ready

## Step 1 — Identify all attached disks

1. Navigate to the VM in the Azure portal
2. Go to Settings → Disks
3. Screenshot the full list of disks (OS disk and all data disks)
4. Record the disk name, size, encryption status, and resource ID for each

## Step 2 — Create snapshots

For each disk:

1. Click on the disk name to open its properties
2. Click “+ Create Snapshot” at the top of the screen
3. Enter a descriptive name following a consistent naming convention, e.g. `YOURCASE_YOURVMDISK_OS_2026-12-29`
4. Select “Full” snapshot type (not incremental) for forensic integrity
5. Click “Review + Create”, then screenshot the confirmation screen
6. Click “Create” and wait for completion
7. Screenshot the deployment details showing Status: OK
8. Click “Go to Resource” and screenshot the snapshot properties

Repeat for every attached disk. Do not skip data disks — they may contain evidence.

> ⚠️ SECURITY REVIEW — Snapshots are stored as Azure resources in the same subscription. If the attacker has subscription-level access, they could delete or modify snapshots. Consider creating snapshots in a separate, locked-down subscription or resource group that the attacker cannot reach. Apply a CanNotDelete resource lock to each snapshot immediately after creation.

> ⚠️ SECURITY REVIEW — Verify that disk encryption (Azure Disk Encryption or server-side encryption with customer-managed keys) is noted for each disk. If the suspect disk is encrypted, the snapshot will also be encrypted, and you will need the encryption keys to analyse it. Document key vault details and ensure the forensic team has access to the keys before proceeding.

## Step 3 — Export and download the snapshot

To obtain a local copy of the snapshot for offline analysis:

**Via the Azure portal:**

> ⚠️ SECURITY REVIEW — The SAS URL generated for snapshot export is a bearer token. Anyone who obtains this URL can download the full disk image. Set the shortest practical expiration time (3600 seconds is the default — consider whether this is too long for your environment). Never share the SAS URL over email, chat, or any unencrypted channel. For highly sensitive investigations, use a private endpoint on the storage account instead of a public SAS URL to keep the download entirely within your Azure network.

1. Go to the snapshot resource
2. Click “Export” (or “Download”)
3. Set the SAS URL expiration time (e.g. 3600 seconds)
4. Click “Generate URL”
5. Use the generated URL to download the VHD file

**Via Azure CLI:**

```
az snapshot grant-access \
  --resource-group <ResourceGroup> \
  --name <SnapshotName> \
  --duration-in-seconds 3600 \
  --access-level Read
```

Then download with azcopy:

```
azcopy copy "<SAS_URL>" ./evidence/snapshot.vhd
```

## Step 4 — Verify snapshot integrity

After downloading, hash the VHD file immediately:

```
sha256sum ./evidence/snapshot.vhd > ./evidence/snapshot.vhd.sha256
```

Record the hash value in your evidence log. This hash proves the evidence has not been altered since acquisition.

## Step 5 — Create an analysis copy

Never analyse the original snapshot. Instead:

1. Create a managed disk from the snapshot in the Azure portal
2. Attach it as a data disk (not boot disk) to a dedicated forensic analysis VM
3. Mount it read-only
4. Work only on this copy

> ⚠️ SECURITY REVIEW — The forensic analysis VM must be hardened and isolated. It should have no public IP, restricted RBAC, and sit in a dedicated forensic VNet. Mounting a potentially compromised disk image on an improperly secured VM risks lateral movement if the image contains auto-executing malware (e.g. compromised systemd units or cron jobs that trigger on mount). Mount read-only and disable auto-execution.

## Disk imaging checklist

- [ ] Confirm VM is isolated and still running
- [ ] Navigate to VM → Settings → Disks and screenshot disk list
- [ ] Record disk name, size, encryption status, and resource ID for each disk
- [ ] Create full snapshot of OS disk (screenshot confirmation)
- [ ] Create full snapshot of each data disk (screenshot confirmation)
- [ ] Export snapshots and download VHD files
- [ ] Hash each VHD file (SHA-256) and record in evidence log
- [ ] Store evidence in access-controlled, immutable storage
- [ ] Create analysis copy (managed disk attached read-only to forensic VM)
- [ ] Complete evidence log entries for all collected items
