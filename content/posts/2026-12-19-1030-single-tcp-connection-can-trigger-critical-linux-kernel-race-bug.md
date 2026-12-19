---
title: "Single TCP Connection Can Trigger Critical Linux Kernel Race Bug"
description: "New research shows the Linux kernel TCP use‑after‑free flaw can be exploited without Multipath TCP, underscoring the need for patched kernels."
date: 2026-12-19T10:30:02+00:00
category: "Cybersecurity"
tags: ["linux", "kernel", "tcp", "vulnerability", "patch"]
source_name: "The Hacker News"
source_url: "https://thehackernews.com/2026/12/google-finds-new-way-to-trigger.html"
image: "https://live.staticflickr.com/6056/6313082403_3fd40bd284_b.jpg"
image_alt: "Backside of server rack"
image_credit: "rexhammock"
image_credit_url: "https://www.flickr.com/photos/41894170584@N01"
image_source_url: "https://www.flickr.com/photos/41894170584@N01/6313082403"
image_license: "BY-SA 2.0"
image_license_url: "https://creativecommons.org/licenses/by-sa/2.0/"
draft: false
ai_assisted: true
model: "openai/gpt-oss-120b"
---
## What happened  

According to **The Hacker News**, a Google Project Zero researcher demonstrated that a critical race condition in the Linux kernel’s TCP handling can be triggered over a single, ordinary TCP connection. The flaw, identified as CVE‑2026‑98432, resides in the code that creates new IPv4 TCP sockets. When a connection request arrives, the kernel passes the request’s IP options to the new socket without copying them. If a retransmission occurs at just the right moment, one CPU core may read those options after another core has already freed the memory, resulting in a use‑after‑free condition.  

The researcher reproduced the bug on a modified kernel that deliberately widened the timing window, but the report makes clear that the test was a proof‑of‑concept and does not claim the technique is practical for real‑world attacks. The key finding is that disabling Multipath TCP (MPTCP) does **not** protect a server; the vulnerability can be reached through a normal TCP flow.  

The issue has existed since kernel version 4.4, meaning any unpatched system that accepts inbound IPv4 TCP connections could be affected. The kernel team rates the bug as 9.8 / 10 on the CVSS scale, and a fix has been available in stable releases since October.

## Why it matters  

### Broad attack surface  
Because the bug is triggered during the fundamental process of establishing a TCP connection, it applies to any service that listens on IPv4 TCP ports—SSH, web servers, databases, you name it. The earlier focus on MPTCP gave a false sense of security to administrators who disabled the feature, assuming they were out of the bug’s reach.  

### Use‑after‑free severity  
A use‑after‑free can lead to memory corruption, which in turn can enable privilege escalation or arbitrary code execution if an attacker can reliably exploit the race. While the published test did not achieve code execution, the kernel’s own CVSS score reflects the high potential impact.  

### Long‑standing exposure  
The vulnerability dates back to kernel 4.4, a release that many long‑term support distributions still base newer kernels on. Systems that have not been updated in years may still be running vulnerable kernels, even if they never enabled MPTCP.  

### Real‑world relevance  
Previous demonstrations, including an AI‑generated exploit that ran commands as root on a server with an MPTCP listener, showed that the flaw can be weaponized under the right conditions. Subsequent advisories from language runtimes and major Linux vendors clarified that the bug is not limited to MPTCP, reinforcing the urgency of applying the fix.

## What you can do  

### 1. Verify your kernel version  

Check the currently running kernel and compare it against the fixed releases listed in the CVE record (e.g., 5.10.272, 5.15.223, 6.1.190, 6.2.x).  

```bash
uname -r
```

If the output shows a version older than the first fixed release for your distribution line, you are vulnerable.

### 2. Update to a patched kernel  

Use your distribution’s package manager to install the latest kernel package. Below are common commands; run the one that matches your system.  

```bash
# Debian / Ubuntu
sudo apt update && sudo apt full-upgrade

# Fedora / RHEL / CentOS
sudo dnf update kernel

# openSUSE
sudo zypper refresh && sudo zypper update kernel
```

After updating, reboot to load the new kernel:

```bash
sudo reboot
```

### 3. Confirm the fix is active  

Once the system is back online, re‑run `uname -r` to ensure the new kernel is in use. You can also check the kernel changelog for the entry that mentions the TCP use‑after‑free fix.

### 4. Harden network handling (defense in depth)  

Even with the patch applied, reducing the attack surface is good practice:

- **Disable unused services**: Stop any daemons that listen on unnecessary ports.  
- **Enable firewall rules**: Restrict inbound traffic to only required ports (e.g., using `ufw` or `firewalld`).  
- **Use TCP wrappers**: For services that support it, limit which hosts can connect.  

Example using `ufw` to allow only SSH from a trusted subnet:

```bash
sudo ufw allow from 192.0.2.0/24 to any port 22
sudo ufw enable
```

### 5. Monitor for abnormal kernel messages  

The kernel’s `dmesg` output may contain warnings if a use‑after‑free is detected (e.g., KASAN reports). Set up log monitoring to alert on such messages.

```bash
sudo journalctl -k | grep -i "use after free"
```

If you see repeated alerts, investigate the offending process and consider contacting your distro’s security team.

### 6. Stay informed  

Subscribe to security mailing lists for your distribution (e.g., Debian Security Announce, Red Hat CVE notifications) and to upstream Linux kernel announcements. Promptly applying security updates is the most reliable mitigation.

## Key takeaways  

- The Linux kernel TCP use‑after‑free bug (CVE‑2026‑98432) can be triggered without MPTCP, meaning any inbound IPv4 TCP connection is a potential vector.  
- The flaw has existed since kernel 4.4; unpatched systems are still at risk.  
- A kernel fix has been available for several months; updating to a patched kernel eliminates the vulnerability.  
- Disabling MPTCP alone is insufficient—apply the kernel update and employ standard hardening practices.  
- Ongoing monitoring and timely patch management remain the best defenses against kernel‑level bugs.
