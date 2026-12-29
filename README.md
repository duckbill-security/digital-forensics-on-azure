# Azure Digital Forensics — Standard Operating Procedures

> ⚠️ **DRAFT** — These procedures have not been validated in a live environment. Test each procedure end-to-end in a non-production Azure subscription before relying on them during an incident.

Standard Operating Procedures for conducting digital forensics and incident response (DFIR) on Azure Linux virtual machines. Covers the full forensic workflow from initial VM isolation through to evidence analysis on a forensic workstation.

## Procedures

| # | Document | Description |
|---|----------|-------------|
| 1 | [Overview](01-overview.md) | Documentation setup, evidence handling, chain of custody, and cross-cutting security review checklist |
| 2 | [Isolating the VM](02-isolating.md) | Network isolation using NSG deny-all rules and NIC detachment, with security considerations for partial isolation windows |
| 3 | [Disk Imaging](03-disk-imaging.md) | Creating Azure disk snapshots, exporting via SAS URL, and hash verification for evidence integrity |
| 4 | [Memory Imaging](04-memory-imaging.md) | Two methods for capturing volatile memory — AVML (Microsoft's tool, no kernel module) and LiME (kernel module approach) — with full security review callouts |
| 5 | [Forensic Workstation](05-forensic-workstation.md) | Setting up an analysis environment (Azure VM or off-domain air-gapped laptop), mounting evidence with hardened flags, and running Volatility 3 |

## Key Security Considerations

Each procedure document includes **Security Review Required** callouts for areas that need manual verification against your environment's security posture. Cross-cutting concerns documented in the Overview include:

- SSH public IP exposure during compiler instance access (use Azure Bastion)
- SAS URL bearer token handling and expiry
- Supply chain risks when cloning tools onto forensic instances
- Partial isolation windows during NSG rule changes
- Azure AD / Entra ID compromise implications
- Forensic VM hardening requirements
- Evidence disk auto-execution risks (hardened mount flags: `ro,noexec,nosuid,nodev`)
- Activity Log integrity and tampering risks

## Prerequisites

- Azure subscription with appropriate RBAC permissions
- Familiarity with Azure Portal, CLI, and Serial Console
- SSH key pair for VM access
- Understanding of Linux forensics fundamentals

## Usage

These SOPs are designed to be followed sequentially during an incident:

1. **Document** — Screenshot the current state (Overview)
2. **Isolate** — Cut network access to the compromised VM
3. **Image disk** — Snapshot and export the OS disk
4. **Image memory** — Capture volatile memory before it's lost
5. **Analyse** — Mount evidence on a forensic workstation

## Status

🚧 **Draft** — All procedures require testing and validation before use in production incidents. Each document carries a draft warning banner. Security review callouts must be assessed against your specific Azure environment and organisational policies.

## Contributing

Review each security callout and test procedures in a non-production environment. Update procedures based on findings and submit changes via pull request.

## License

Internal use — adjust as appropriate for your organisation.
