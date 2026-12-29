# Memory Imaging on Azure

> ⚠️ DRAFT — This procedure has not been validated in a live environment. Test it end-to-end in a non-production Azure subscription before relying on it during an incident. Verify every command against your specific OS version and Azure region.

Memory imaging captures volatile evidence (running processes, active connections, loaded kernel modules, encryption keys, in-memory malware) that is destroyed on reboot or shutdown. The method below minimises commands run on the suspect system and avoids installing packages directly, preserving the chain of custody.

The suspect system must already be isolated (see the Isolating sub page) before this phase begins. Do not restart or shut down the VM at any point.

## Overview

The process has three stages:

1. Create a clean instance with the same OS image to compile the LiME kernel module
2. Copy the compiled module to an Azure managed disk
3. Attach that disk to the isolated suspect system and capture memory via Serial Console

A matching instance is used instead of cloning the suspect system because the suspect is isolated for security reasons — reintroducing a copy to the network to download packages would re-expose the environment to risk. A generic LiME module is avoided because loading an untested kernel module can cause instability or a reboot, destroying the very evidence you need.

## Method A — AVML (recommended to test first)

AVML (Acquire Volatile Memory for Linux) is Microsoft’s open-source memory acquisition tool. It reads memory directly from `/proc/kcore` or `/dev/crash` without loading a kernel module, making it less invasive than LiME. It is a single static binary with no dependencies — no compilation, no matching kernel, no `insmod`.

> ℹ️ AVML avoids the kernel-module risks of LiME (no `insmod`, no `/proc/modules` alteration, no risk of kernel instability). However, it still reads from kernel memory interfaces and writes to disk, which are observable changes. Document these as known alterations.

### Why choose AVML over LiME

- No kernel module compilation required — skips the matching-instance step entirely
- No risk of kernel instability from loading an untested module
- Single static binary — fewer moving parts, less to go wrong
- Maintained by Microsoft, designed for Azure environments
- Supported by Volatility 3 for analysis

### Trade-offs

- Output format differs from LiME’s `.lime` format — some older forensic tools may not support it natively
- Relies on `/proc/kcore` or `/dev/crash` being accessible (some hardened kernels restrict access)
- Less widely documented in traditional DFIR training materials

### Stage A1 — Download AVML on a clean instance

Since the suspect system is network-isolated, AVML must be transferred via a managed disk, the same approach as LiME.

> ⚠️ SECURITY REVIEW — The AVML binary is downloaded from GitHub over the public internet. A compromised binary on the suspect system would invalidate the entire investigation. Verify the SHA-256 hash against the official release page on the Microsoft AVML GitHub repository. If your organisation maintains an internal artefact store, host a verified copy there instead of downloading from GitHub each time.

1. Create a temporary Azure VM (any Linux image — it does not need to match the suspect)
2. SSH into the temporary instance
3. Download the latest AVML release:

```
cd /tmp
wget https://github.com/microsoft/avml/releases/latest/download/avml
chmod +x avml
```

4. Verify the download hash against the official release page on GitHub
5. Screenshot the download and hash verification

> ⚠️ WARNING — Always download AVML from the official Microsoft GitHub repository. Verify the SHA-256 hash against the published release. Using an unverified binary on a suspect system could compromise the investigation.

### Stage A2 — Transfer AVML to the suspect system via managed disk

1. Create a managed disk in the Azure portal (size must be at least as large as the suspect system’s RAM)
2. Attach the disk to the temporary instance
3. Verify the device name with `lsblk`

> ⚠️ DANGER — Triple-check the device name before running `mkfs`. Running it on the wrong device will destroy all data irreversibly. Only run `mkfs` on the temporary instance, never on the suspect system.

4. Format and mount the disk:

```
sudo mkfs /dev/sdc
sudo mkdir /mnt/forensic-temp
sudo mount /dev/sdc /mnt/forensic-temp/
```

5. Copy AVML to the disk and hash it:

```
sudo cp /tmp/avml /mnt/forensic-temp/
sha256sum /mnt/forensic-temp/avml > /mnt/forensic-temp/avml.sha256
cat /mnt/forensic-temp/avml.sha256
```

6. Record the hash in your evidence log
7. Unmount and detach:

```
sudo umount /mnt/forensic-temp
```

8. Detach the disk from the temporary instance via the Azure portal

### Stage A3 — Capture memory from the suspect system

1. Attach the managed disk to the suspect VM via the Azure portal
2. Connect to the suspect VM via Serial Console (the system is network-isolated, so SSH is not available)
3. Verify the disk is attached:

```
lsblk
```

4. Mount the disk:

```
mkdir /mnt/forensic-temp
mount /dev/sdc /mnt/forensic-temp/
cd /mnt/forensic-temp/
```

5. Verify the AVML hash matches the one from Stage A2:

```
sha256sum ./avml
```

Compare against the hash in your evidence log. If they do not match, do not proceed.

6. Capture volatile state before running AVML (these files preserve the baseline before memory capture alters anything):

```
ps auxf > /mnt/forensic-temp/pre-capture-ps.txt
ss -tlnp > /mnt/forensic-temp/pre-capture-ss.txt
netstat -an > /mnt/forensic-temp/pre-capture-netstat.txt
dmesg > /mnt/forensic-temp/pre-capture-dmesg.txt
cat /proc/modules > /mnt/forensic-temp/pre-capture-modules.txt
last -a > /mnt/forensic-temp/pre-capture-last.txt
who > /mnt/forensic-temp/pre-capture-who.txt
```

7. Run AVML to capture memory:

```
sudo ./avml /mnt/forensic-temp/compromised.avml
```

> ℹ️ If AVML fails with a permissions error, `/proc/kcore` or `/dev/crash` may be restricted on this kernel. Fall back to Method B (LiME).

8. Once capture completes, unmount and detach:

```
cd /
umount /mnt/forensic-temp
```

### Stage A4 — Retrieve and secure the evidence

1. Detach the disk from the suspect VM
2. Attach it to your forensic analysis VM
3. Mount it read-only and hash the memory image:

```
sha256sum compromised.avml > compromised.avml.sha256
```

4. Record the hash in your evidence log
5. Store the image and all pre-capture files in access-controlled, immutable storage

### AVML checklist

- [ ] Create temporary instance (any Linux image)
- [ ] Download AVML from official Microsoft GitHub release
- [ ] Verify AVML download hash against official release
- [ ] Create managed disk (size >= suspect RAM)
- [ ] Verify correct device name with lsblk before running mkfs
- [ ] Format, mount, copy AVML to disk
- [ ] Hash AVML on disk and record in evidence log
- [ ] Unmount and detach disk from temporary instance
- [ ] Attach disk to suspect VM
- [ ] Connect via Serial Console
- [ ] Verify AVML hash matches evidence log
- [ ] Capture volatile state (ps, ss, netstat, dmesg, modules, last, who)
- [ ] Run AVML to capture memory
- [ ] If AVML fails, fall back to Method B (LiME)
- [ ] Unmount and detach disk from suspect VM
- [ ] Attach disk to forensic analysis VM
- [ ] Hash the memory image (SHA-256) and record in evidence log
- [ ] Hash pre-capture volatile state files and record in evidence log
- [ ] Store all evidence in immutable, access-controlled storage
- [ ] Delete temporary instance and log the cleanup

## Method B — LiME (fallback if AVML is not suitable)

LiME (Linux Memory Extractor) captures memory by loading a kernel module via `insmod`. It is the more established tool in DFIR training and produces the widely supported `.lime` format. Use this method when AVML cannot access `/proc/kcore` or `/dev/crash` (e.g. hardened kernels), when your analysis toolchain requires LiME format, or when AVML fails during testing.

> ⚠️ WARNING — LiME requires loading a kernel module on the suspect system via `insmod`. This modifies the running kernel: it adds an entry to `/proc/modules`, writes to the kernel ring buffer (`dmesg`), and may trigger udev events. These changes must be documented as known alterations to the evidence. There is also a small risk of kernel instability or reboot, which would destroy volatile evidence.

### Identify the suspect system’s OS image

1. Go to Virtual Machines in the Azure portal
2. Click on the suspect VM
3. Screenshot the VM details page
4. Note the “Source Image Details” (e.g. `Ubuntu 22_04-lts-gen2`)
5. Note the RAM size — this determines the minimum disk size needed later

### Create the compiler instance

1. Go to Virtual Machines and click “+ Create” then “Azure Virtual Machines”
2. Name it descriptively (e.g. `lime-compiler-temp-instance`)
3. Select the same image identified above
4. Click “Review + Create”, review, then click “Create”
5. Download the SSH key file when prompted
6. Screenshot the deployment confirmation

### Compile the LiME module

> ⚠️ SECURITY REVIEW — This step SSHs to the compiler instance via its public IP address. This exposes the instance to the internet during the connection window. Risks:
>
> - If the attacker is monitoring the Azure subscription, they could see the new instance and attempt to interfere with it or the compiled LiME module
> - The SSH key is downloaded to the investigator’s workstation — if that machine is compromised, the key is compromised
> - The default `azureuser` username is well known and targeted by brute-force attacks
>
> Recommended alternatives (test which works for your environment):
>
> - **Azure Bastion** — provides browser-based SSH through the Azure portal with no public IP. This is the preferred method.
> - **Serial Console** — the same method used for the suspect system. No network exposure at all.
> - **NSG lockdown** — if a public IP is unavoidable, restrict inbound SSH (port 22) to the investigator’s specific IP address only, not 0.0.0.0/0. Remove the rule immediately after use.
> - **Private VNet** — place the compiler instance in a VNet with outbound-only internet (for `git clone`) and use Bastion to reach it.
>
> Whichever method is chosen, document it and delete the compiler instance immediately after the lime.ko file is copied.

SSH into the new instance:

```
ssh -i private_key.pem azureuser@[IP Address]
```

Note: The default username for Azure Linux VMs is `azureuser`.

> ⚠️ SECURITY REVIEW — `git clone` downloads the LiME source code from GitHub over the public internet. A supply-chain attack on the LiME repository could deliver a compromised module. Verify the repository URL is the official 504ensicsLabs/LiME repository. Consider cloning to a trusted internal system first, reviewing the source, and then transferring it to the compiler instance via managed disk rather than cloning directly on it. At minimum, compare the cloned commit hash against the latest known-good release on GitHub.

Install LiME and compile:

```
cd /tmp
git clone https://github.com/504ensicsLabs/LiME.git
cd LiME/src/
sudo apt install --reinstall gcc-11
sudo ln -s -f /usr/bin/gcc-11 /usr/bin/gcc
make
```

If `make` completes without errors, a `lime.ko` file is created with the kernel version in its name, e.g. `lime-6.5.0-1019-azure.ko`. Screenshot the output confirming successful compilation.

## Stage 2 — Copy the module to a managed disk

Since the suspect system is network-isolated, the compiled module must be transferred via an Azure managed disk. This is the fastest and most reliable method.

### Stage B2 — Create the disk

1. Search for “Disks” in the Azure portal search bar
2. Click “+ Create”
3. Create a new resource group (or use an existing forensic one)
4. Name the disk descriptively
5. Set the size — it must be at least as large as the suspect system’s RAM (the default 1 TB is excessive; 64 GB is typically sufficient)
6. Click “Review + Create”, review, then click “Create”
7. Screenshot the confirmation

### Attach the disk to the compiler instance

1. Go to Virtual Machines and select the compiler instance
2. Go to Settings → Disks
3. Click “Attach Existing Disks”, select the new disk, click “Apply”
4. SSH into the compiler instance and verify with `lsblk` — the disk should appear as `sdc`

### Stage B2 — Format, mount, and copy

> ⚠️ DANGER — Running `mkfs` on the wrong device will destroy all data on it. Triple-check the device name with `lsblk` before proceeding. On the suspect system this would be catastrophic and irreversible. Only run `mkfs` on the compiler instance, never on the suspect system.

Create a filesystem on the new disk:

```
sudo mkfs /dev/sdc
```

Create a mount point and mount:

```
sudo mkdir /mnt/forensic-temp
sudo mount /dev/sdc /mnt/forensic-temp/
```

Copy the compiled module:

```
sudo cp /tmp/LiME/src/lime-6.5.0-1019-azure.ko /mnt/forensic-temp/
```

Unmount and detach:

Hash the module before transfer to verify integrity later:

```
sha256sum /tmp/LiME/src/lime-6.5.0-1019-azure.ko > /tmp/lime.ko.sha256
cat /tmp/lime.ko.sha256
```

Record this hash in your evidence log. You will verify it on the suspect system before loading the module.

```
sudo umount /mnt/forensic-temp
```

Then detach the disk from the compiler instance via the Azure portal (Settings → Disks → detach).

## Stage B3 — Capture memory from the suspect system

### Stage B3 — Connect via Serial Console

The suspect system is network-isolated, so SSH is not available. Use Azure Serial Console instead:

1. Go to Virtual Machines and select the suspect VM
2. Click “Connect” and choose “Serial Console”
3. A browser-based console session opens

### Stage B3 — Verify the module hash

Before loading the module, verify its SHA-256 hash matches the one recorded on the compiler instance:

```
sha256sum /mnt/forensic-temp/lime-6.5.0-1019-azure.ko
```

Compare the output against the hash in your evidence log. If they do not match, do not proceed — the module may have been tampered with.

### Stage B3 — Capture volatile state before loading LiME

Loading a kernel module alters the system. Before running `insmod`, capture the current volatile state so you have a record of what was running before the module load changed anything:

```
ps auxf > /mnt/forensic-temp/pre-capture-ps.txt
ss -tlnp > /mnt/forensic-temp/pre-capture-ss.txt
netstat -an > /mnt/forensic-temp/pre-capture-netstat.txt
dmesg > /mnt/forensic-temp/pre-capture-dmesg.txt
cat /proc/modules > /mnt/forensic-temp/pre-capture-modules.txt
last -a > /mnt/forensic-temp/pre-capture-last.txt
who > /mnt/forensic-temp/pre-capture-who.txt
```

These files preserve evidence of running processes, network connections, loaded kernel modules, kernel logs, and login activity at the moment before the memory capture tool was loaded.

### Stage B3 — Attach the disk and capture

1. Attach the managed disk (containing `lime.ko`) to the suspect VM via the portal (Settings → Disks → Attach Existing Disks)
2. In the Serial Console, verify the disk is attached:

```
lsblk
```

3. Create a mount point and mount:

```
mkdir /mnt/forensic-temp
mount /dev/sdc /mnt/forensic-temp/
cd /mnt/forensic-temp/
```

> ⚠️ WARNING — `insmod` modifies the running kernel. It will add an entry to `/proc/modules`, write to the kernel ring buffer (`dmesg`), and may trigger udev events. This is unavoidable with LiME but must be documented as a known alteration to the evidence. The pre-capture volatile state files recorded above provide the baseline for comparison.

4. Load the LiME module and capture memory:

```
insmod ./lime-6.5.0-1019-azure.ko "path=compromised.lime format=lime"
```

5. Once capture completes, change directory and unmount:

```
cd /
umount /mnt/forensic-temp
```

The memory image (`compromised.lime`) is now saved on the managed disk.

### Stage B4 — Retrieve and secure the evidence

1. Detach the disk from the suspect VM
2. Attach it to your forensic analysis VM
3. Mount it read-only and hash the memory image immediately:

```
sha256sum compromised.lime > compromised.lime.sha256
```

4. Record the hash in your evidence log
5. Store the image in access-controlled, immutable storage

## Cleanup

- Delete the compiler instance once the module is no longer needed
- Do not delete the managed disk until the memory image has been securely copied and verified
- Screenshot and log all cleanup actions

## LiME checklist

- [ ] Confirm suspect VM is isolated and still running
- [ ] Identify suspect VM’s source image and RAM size
- [ ] Create matching compiler instance with the same OS image
- [ ] SSH into compiler instance and compile LiME module
- [ ] Screenshot successful compilation
- [ ] Hash lime.ko on compiler instance and record in evidence log
- [ ] Create managed disk (size >= suspect RAM)
- [ ] Verify correct device name with lsblk before running mkfs
- [ ] Attach disk to compiler instance, format, mount, and copy lime.ko
- [ ] Unmount and detach disk from compiler instance
- [ ] Attach disk to suspect VM
- [ ] Connect to suspect VM via Serial Console
- [ ] Verify lime.ko hash matches the hash from the compiler instance
- [ ] Capture volatile state (ps, ss, netstat, dmesg, modules, last, who) before insmod
- [ ] Document that insmod will alter the running kernel as a known evidence modification
- [ ] Mount disk and run insmod to capture memory
- [ ] Unmount disk from suspect VM
- [ ] Attach disk to forensic analysis VM
- [ ] Hash the memory image (SHA-256) and record in evidence log
- [ ] Hash the pre-capture volatile state files and record in evidence log
- [ ] Store all evidence in immutable, access-controlled storage
- [ ] Delete compiler instance and log the cleanup
