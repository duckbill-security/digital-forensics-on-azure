# Azure Digital Forensics Procedures

> ⚠️ DRAFT — These procedures have not been validated in a live environment. Test each procedure end-to-end in a non-production Azure subscription before relying on them during an incident. Verify every command against your specific OS version and Azure region.

Dec 29, 2026 · @David

## Phase 1 — Documentation Setup

Before making any changes to the environment, establish a documentation practice. Every action taken during the investigation must be recorded to maintain the integrity of the evidence chain.

### Why screenshot everything

Azure portal changes (deleting NSG rules, adding deny rules, detaching network interfaces) are destructive — the original state cannot be recovered once modified. Screenshots serve as:

- Proof of the system’s original configuration before isolation
- Evidence that correct procedures were followed
- A verifiable record for legal proceedings or internal review

### What to capture

| Item | When to screenshot | Why |
| --- | --- | --- |
| Original NSG inbound rules | Before deleting any rules | Proves the network posture at time of detection |
| Original NSG outbound rules | Before deleting any rules | May reveal attacker-configured exfiltration paths |
| Each rule deletion confirmation | As each rule is removed | Documents the sequence of isolation steps |
| New deny-all rule (inbound) | After creation | Confirms isolation was applied correctly |
| New deny-all rule (outbound) | After creation | Confirms isolation was applied correctly |
| Private network interface list | Before detaching | Records internal connectivity at time of incident |
| VM overview and properties | Before any changes | Captures instance metadata, IP addresses, resource group |
| Azure Activity Log entries | At start of investigation | Records recent administrative actions on the resource |

### Documentation tools

Use timestamped filenames (e.g. `2026-12-29_1430_NSG_inbound_original.png`) and store screenshots in a dedicated evidence folder with restricted access. Record who took each screenshot, when, and from which workstation.

## Procedures

Follow these procedures in order. Each phase must complete before the next begins.

1. Isolating — Block all network traffic and detach private interfaces
2. Memory Imaging — Compile a matching LiME module, transfer via managed disk, and capture memory through Serial Console
3. Disk Imaging — Create full snapshots of all attached disks and export VHD files
4. Forensic Workstation — Set up an Azure forensic VM or off-domain air-gapped laptop and mount evidence for analysis

## Security review required

This guide is a draft adapted from training material. Every step must be manually reviewed against your organisation’s security posture and Azure configuration before use in a live incident. The following cross-cutting security concerns apply to all procedures and are flagged with ⚠️ SECURITY REVIEW markers in each sub page.

| Concern | Where it applies | What to verify |
| --- | --- | --- |
| Azure subscription compromise | All procedures | If the attacker has Azure AD or portal access, they can undo isolation, delete snapshots, or tamper with forensic instances. Check Azure AD audit logs and restrict RBAC on forensic resources before starting. |
| Investigator workstation security | All procedures | SSH keys, downloaded VHDs, SAS URLs, and screenshots all pass through the investigator’s workstation. If that machine is compromised, the entire chain of custody is broken. Use a dedicated, hardened forensic workstation. |
| Public IP exposure | Memory Imaging (Method B) | The compiler instance is given a public IP for SSH. Use Azure Bastion or Serial Console instead. If a public IP is unavoidable, lock inbound SSH to the investigator’s IP only. |
| SAS URL as bearer token | Disk Imaging | The snapshot export SAS URL grants download access to anyone who has it. Set short expiration times and do not share the URL over unencrypted channels. Consider using a private endpoint for download. |
| Default credentials | Memory Imaging | The default `azureuser` username is well known. With key-based auth this is low risk, but avoid public IP exposure where possible. |
| Supply chain — downloaded tools | Memory Imaging (both methods) | AVML and LiME are downloaded from GitHub. Verify hashes against official releases. A compromised tool on the suspect system would invalidate the entire investigation. |
| Snapshot and evidence storage | Disk Imaging, Memory Imaging | Snapshots, VHDs, and memory images stored without immutable storage (WORM) or encryption at rest could be tampered with. Enable both. |
| Partial isolation windows | Isolating | Deleting NSG rules one at a time creates brief windows where some traffic is still allowed. Work quickly and document the exact times. |

Every ⚠️ SECURITY REVIEW callout in the sub pages must be resolved and signed off before this guide is approved for production use.

## Phase 5 — Evidence Handling and Chain of Custody

All evidence must be handled in a way that proves it has not been tampered with. Without a verifiable chain of custody, evidence may be inadmissible in legal proceedings or internal disciplinary actions.

### Hashing

Hash every evidence file immediately upon creation using SHA-256:

- Disk snapshot VHD files
- Memory images
- Log exports
- Screenshots

Store hash values in a separate, access-controlled evidence log. Verify hashes before and after any transfer or copy.

### Evidence log

Maintain a written evidence log that records for each item:

| Field | Description |
| --- | --- |
| Evidence ID | Unique identifier (e.g. CASE-2026-001-DISK-01) |
| Description | What it is (OS disk snapshot, memory image, etc.) |
| Source | Azure resource ID or VM name |
| Acquisition time | UTC timestamp of when the evidence was collected |
| Acquired by | Name and role of the person who collected it |
| SHA-256 hash | Hash computed at acquisition time |
| Storage location | Where the evidence is stored (blob, local, etc.) |
| Access record | Who has accessed the evidence and when |

### Storage

- Store evidence in a dedicated Azure Storage Account with access restricted to the forensic team
- Enable immutable blob storage (WORM — Write Once, Read Many) to prevent modification
- Enable Azure Storage logging to record all access
- Keep at least two copies in separate locations
- Do not store evidence on the compromised system or in the same subscription if the subscription itself may be compromised

### Access controls

- Use Azure RBAC to restrict evidence access to named investigators only
- Enable Azure AD audit logging on the evidence storage account
- Require MFA for all access to evidence resources
- Document every access in the evidence log

## Appendix — Quick-Reference Checklist

- [ ] Screenshot VM overview, properties, and IP addresses
- [ ] Screenshot existing NSG inbound rules
- [ ] Screenshot existing NSG outbound rules
- [ ] Delete non-default inbound NSG rules (screenshot each deletion)
- [ ] Add DenyAllInbound rule at priority 100 (screenshot)
- [ ] Delete non-default outbound NSG rules (screenshot each deletion)
- [ ] Add DenyAllOutbound rule at priority 100 (screenshot)
- [ ] Screenshot and detach private network interfaces
- [ ] Verify isolation — screenshot effective rules showing deny-all
- [ ] Confirm VM is still running (do not power off)
- [ ] Capture memory image using AVML or Serial Console
- [ ] Hash memory image (SHA-256) and record in evidence log
- [ ] Navigate to VM → Settings → Disks and screenshot disk list
- [ ] Create full snapshot of OS disk (screenshot confirmation)
- [ ] Create full snapshot of each data disk (screenshot confirmation)
- [ ] Export snapshots and download VHD files
- [ ] Hash each VHD file (SHA-256) and record in evidence log
- [ ] Store evidence in access-controlled, immutable storage
- [ ] Create analysis copy (managed disk attached read-only to forensic VM)
- [ ] Complete evidence log entries for all collected items
- [ ] Verify all screenshots are saved with timestamps and investigator name
