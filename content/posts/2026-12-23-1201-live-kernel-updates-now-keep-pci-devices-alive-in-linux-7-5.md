---
title: "Live Kernel Updates Now Keep PCI Devices Alive in Linux 7.5"
description: "Linux 7.5’s Live Update Orchestrator adds PCI/PCIe device preservation, reducing reboots for critical workloads."
date: 2026-12-23T12:01:23+00:00
category: "Cybersecurity"
tags: ["linux", "kernel", "live-updates", "pci", "kexec"]
source_name: "Phoronix"
source_url: "https://www.phoronix.com/news/Linux-7.5-LUO"
image: "https://live.staticflickr.com/8288/7711730200_9d772ab0a8_b.jpg"
image_alt: "SciFoo 2012"
image_credit: "jurvetson"
image_credit_url: "https://www.flickr.com/photos/44124348109@N01"
image_source_url: "https://www.flickr.com/photos/44124348109@N01/7711730200"
image_license: "BY 2.0"
image_license_url: "https://creativecommons.org/licenses/by/2.0/"
draft: false
ai_assisted: true
model: "openai/gpt-oss-120b"
---
## What happened  

According to Phoronix, the latest development cycle for the Linux kernel has merged two previously separate projects – the Kernel HandOver (KHO) framework and the Live Update Orchestrator (LUO). The integration lands in the Linux 7.5 release and expands the Google‑led live‑kernel‑updating approach that relies on **kexec** to swap the running kernel without a full system reboot.  

The headline feature of this merge is the ability to **preserve PCI and PCIe devices across a live kernel swap**. In practice, this means that devices such as network adapters, storage controllers, and GPU cards can remain initialized and bound to the same driver while the kernel image is replaced. The orchestrator coordinates the hand‑off of device state, ensuring that the new kernel inherits the existing device contexts instead of forcing a cold reset.  

No other changes are highlighted in the source material, so the focus remains on this device‑preservation capability and the underlying orchestration improvements that make seamless kernel transitions possible.  

## Why it matters  

### Reducing downtime for mission‑critical services  

Many production environments run workloads that cannot tolerate even a brief interruption – think high‑frequency trading, telecommunication gateways, or industrial control systems. Traditional kernel upgrades require a reboot, which inevitably drops network connections and pauses I/O. By keeping PCI devices alive, administrators can apply security patches, bug fixes, or performance improvements without breaking the data plane.  

### Hardening the attack surface  

Reboots are a natural window for attackers to inject malicious code via compromised boot loaders or firmware. Fewer reboots mean fewer opportunities for such “boot‑time” compromises. Live updates that preserve device state also reduce the need to reload firmware blobs, which can be a source of vulnerabilities if the firmware update process is not fully vetted.  

### Lowering operational cost  

Data‑center operators often schedule maintenance windows during off‑peak hours to avoid SLA violations. Live updates shrink or eliminate these windows, freeing up staff time and reducing the overhead associated with orchestrating coordinated reboots across clusters.  

### Enabling smoother continuous‑delivery pipelines  

In environments that practice “in‑place” kernel upgrades as part of a continuous‑delivery model, the ability to keep devices active simplifies automation. CI/CD tools can trigger a kernel swap, verify that critical devices remain functional, and roll back automatically if a health check fails, all without touching the underlying hardware.  

## What you can do  

### 1. Verify hardware compatibility  

Not every PCI device will automatically work with the live‑preservation path. Start by checking the kernel’s device driver logs after a test swap:

```bash
# Perform a dry‑run kernel swap (no actual kexec)
sudo luo --dry-run --preserve-pci
```

If the command reports missing driver hooks or “device not preserved” warnings, consult the driver’s documentation or upstream mailing list for any required patches.  

### 2. Enable the orchestrator on your system  

Most distributions ship the LUO tools as optional packages. Install them and enable the systemd service that watches for kernel updates:

```bash
# Debian/Ubuntu
sudo apt install live-update-orchestrator

# Enable the service
sudo systemctl enable --now luo-watcher.service
```

> **Warning:** Enabling automatic kernel swaps on production systems should be done only after thorough testing in a staging environment.  

### 3. Test the workflow in a controlled environment  

Create a snapshot or use a virtual machine to simulate the live update:

```bash
# Load a new kernel image into memory (replace /boot/vmlinuz‑new)
sudo kexec -l /boot/vmlinuz-new --initrd=/boot/initrd.img-new --reuse-cmdline

# Execute the swap
sudo kexec -e
```

After the swap, run `lspci -k` to confirm that critical devices are still bound to their drivers and that no “unbound” state appears.  

### 4. Integrate health checks into your automation  

A simple script can verify that network interfaces are still up and that storage devices are accessible:

```bash
#!/usr/bin/env bash
# health_check.sh – returns non‑zero on failure

# Check network
if ! ip link show up | grep -q "eth0"; then
    echo "Network interface down"
    exit 1
fi

# Check a block device
if ! lsblk | grep -q "/dev/sda"; then
    echo "Primary disk missing"
    exit 1
fi

exit 0
```

Configure your orchestrator or CI system to run this script immediately after a kernel swap and to trigger a rollback if it exits with an error.  

### 5. Keep your firmware up to date  

Live preservation does not replace the need for secure firmware. Use tools like `fwupd` to ensure that the BIOS/UEFI and device firmware are current, reducing the chance that a preserved device carries a known vulnerability.  

```bash
sudo fwupd refresh
sudo fwupd get-updates
```

### 6. Monitor kernel logs for anomalies  

After each live update, inspect the kernel ring buffer for warnings related to device hand‑off:

```bash
sudo dmesg | grep -i "luo\|pci\|handover"
```

Any unexpected messages should be investigated before rolling the change out to a broader fleet.  

## Key takeaways  

- Linux 7.5 merges the Kernel HandOver and Live Update Orchestrator projects, delivering a kexec‑based live‑kernel‑update path that can keep PCI/PCIe devices active.  
- Preserving devices eliminates the need for a full reboot, which translates to higher availability, a smaller attack surface, and lower operational overhead.  
- Before adopting the feature in production, verify driver support, test the swap in a sandbox, and integrate automated health checks to catch regressions quickly.  
- Keep firmware current and monitor kernel logs to ensure the hand‑off process remains clean.  

By embracing live kernel updates with PCI preservation, Linux administrators can move toward truly zero‑downtime maintenance while tightening the security posture of their systems.
