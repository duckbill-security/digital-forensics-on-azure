# Isolating a Suspect Azure Instance

> ⚠️ DRAFT — This procedure has not been validated in a live environment. Test it end-to-end in a non-production Azure subscription before relying on it during an incident. Verify every command against your specific OS version and Azure region.

Isolation prevents the attacker from maintaining access, exfiltrating data, or destroying evidence. It must complete before any disk or memory capture begins — collecting evidence while the system still has network access risks the attacker wiping traces during the process.

## Before you start — screenshot everything

Every change made during isolation is destructive: the original NSG rules cannot be recovered once deleted. Before touching anything, capture screenshots of:

- The VM overview page (instance name, IP addresses, resource group, region)
- All existing NSG inbound security rules
- All existing NSG outbound security rules
- All attached network interfaces
- The Azure Activity Log for recent actions on this resource

Use timestamped filenames (e.g. `2026-12-29_1430_NSG_inbound_original.png`) and store them in a dedicated, access-controlled evidence folder. Record who took each screenshot, when, and from which workstation.

> ⚠️ SECURITY REVIEW — Deleting NSG rules one at a time creates brief windows where partial access remains. An attacker with active sessions may exploit the gap between individual rule deletions. Review whether your Azure environment supports applying a complete deny-all rule set in a single operation, or whether rules can be replaced atomically rather than deleted individually. Document the exact timestamps of each change.

> ⚠️ SECURITY REVIEW — If the attacker has compromised an Azure AD account with contributor or owner access to this resource group, they can undo the isolation through the portal, CLI, or API at any time. Before starting isolation, check the Azure AD audit log and sign-in logs for the subscription. Consider restricting RBAC on the resource group to the forensic team only, and enable a resource lock (CanNotDelete) on the suspect VM to prevent deletion.

> ⚠️ SECURITY REVIEW — Azure Activity Log records all NSG changes. An attacker with sufficient privileges could clear or modify these logs. Export the Activity Log for the suspect VM’s resource group before making any changes, and store the export in a separate subscription or storage account the attacker cannot reach.

## Step 1 — Block inbound traffic

1. Go to the VM’s network settings and open the Network Security Group
2. Click “Inbound Security Rules” in the left menu
3. Screenshot the current rules (if not already done)
4. Delete all rules except the default rules — screenshot each deletion
5. Click “+ Add” to create a new rule:
   - Source: Any
   - Source port ranges: \*
   - Destination: Any
   - Destination port ranges: \*
   - Protocol: Any
   - Action: Deny
   - Priority: 100
   - Name: DenyAllInbound\_Forensic
6. Screenshot the completed rule

## Step 2 — Block outbound traffic

Repeat the same procedure for Outbound Security Rules:

1. Click “Outbound Security Rules” in the left menu
2. Screenshot existing rules
3. Delete all non-default rules — screenshot each deletion
4. Add a deny-all outbound rule with priority 100
5. Name it `DenyAllOutbound_Forensic`
6. Screenshot the completed rule

## Step 3 — Remove private network interfaces

If the VM has network interfaces connected to a private virtual network (VNet), these must also be detached:

1. Navigate to VM settings and list all attached NICs
2. Screenshot the NIC list
3. Detach or delete each non-primary NIC connected to private networks
4. Screenshot the result showing the NIC has been removed

Once all steps are complete, the instance is fully isolated. No inbound or outbound traffic can reach the VM, and no lateral movement through private networks is possible.

## Step 4 — Verify isolation

Confirm isolation by checking:

- The NSG effective rules show deny-all for both directions
- No additional NICs are attached
- The VM is still running (do not shut it down — volatile memory is needed for memory imaging)

Screenshot the verification results.

> ⚠️ SECURITY REVIEW — This checklist assumes the attacker does not have Azure portal access. If subscription-level compromise is suspected, isolation via NSG alone may be insufficient. Consider moving the VM to an isolated resource group, revoking all role assignments except the forensic team, and using Azure Policy to prevent NSG modifications.

## Isolation checklist

- [ ] Screenshot VM overview, properties, and IP addresses
- [ ] Screenshot existing NSG inbound rules
- [ ] Screenshot existing NSG outbound rules
- [ ] Delete non-default inbound NSG rules (screenshot each deletion)
- [ ] Add DenyAllInbound\_Forensic rule at priority 100 (screenshot)
- [ ] Delete non-default outbound NSG rules (screenshot each deletion)
- [ ] Add DenyAllOutbound\_Forensic rule at priority 100 (screenshot)
- [ ] Screenshot and detach private network interfaces
- [ ] Verify isolation — screenshot effective rules showing deny-all
- [ ] Confirm VM is still running (do not power off)
