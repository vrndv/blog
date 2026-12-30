---
title: "Linux 7.5 Boosts Dentry Reference Counting Performance Up to Four‑Fold"
description: "A recent kernel patch merged into Linux 7.5 dramatically improves dentry refcount scalability, delivering up to 4.2× speed gains in filesystem workloads."
date: 2026-12-30T12:36:17+00:00
category: "Tech Explained"
tags: ["linux", "kernel", "performance", "filesystems", "benchmarking"]
source_name: "Phoronix"
source_url: "https://www.phoronix.com/news/Linux-7.5-Dentry-Refcounts"
image: "https://live.staticflickr.com/3600/3795653106_4d001c3500_b.jpg"
image_alt: "Server Room Prior to Upgrade"
image_credit: "jmlawlor"
image_credit_url: "https://www.flickr.com/photos/88687725@N00"
image_source_url: "https://www.flickr.com/photos/88687725@N00/3795653106"
image_license: "BY 2.0"
image_license_url: "https://creativecommons.org/licenses/by/2.0/"
draft: false
ai_assisted: true
model: "openai/gpt-oss-120b"
---
## What happened  

During the final stage of the Linux 7.5 development cycle, Linus Torvalds accepted a set of patches that refine how the kernel tracks reference counts for dentries—the in‑memory representations of directory entries. The changes rework the underlying data structures to reduce contention when many threads update dentry refcounts simultaneously. Benchmarks run by Phoronix show the new code can deliver performance improvements of up to **4.2×** compared with the previous kernel version, especially in workloads that create, delete, or traverse large numbers of files across multiple CPUs.

The patches were merged late in the merge window but were approved quickly because they offered a clear, measurable benefit without altering the external behavior of the filesystem interfaces.

## Why it matters  

### Filesystem scalability  

Dentries are a core part of the VFS (Virtual File System) layer. Every pathname lookup, file creation, or directory traversal touches a dentry, and the kernel must keep a reference count to know when the object can be reclaimed. On systems with many cores or heavy I/O—such as build servers, database clusters, or high‑performance compute nodes—concurrent updates to these counters can become a bottleneck, leading to lock contention and degraded throughput.

Improving the scalability of dentry refcounts directly translates to faster directory operations, reduced latency for metadata‑heavy workloads, and better overall system responsiveness under load.

### Real‑world impact  

While the benchmark suite used by Phoronix focuses on synthetic tests, the underlying pattern mirrors real applications: large source trees, container image extraction, CI pipelines, and big‑data processing often involve massive numbers of small file operations. A four‑fold speedup in the kernel’s handling of those operations can shave seconds or even minutes off long‑running jobs, lower CPU usage, and free up cores for actual compute work.

### Kernel health and future work  

The patch set demonstrates the Linux community’s ongoing effort to keep the kernel efficient as hardware scales. By addressing a low‑level contention point, developers avoid the need for more invasive redesigns later. It also serves as a reminder that performance regressions can hide in seemingly innocuous reference‑count code.

## What you can do  

If you run workloads that stress the filesystem metadata path, consider testing Linux 7.5 (or newer) to see whether the dentry improvements benefit your environment.

### Quick test on a disposable VM  

```bash
# 1. Install a recent kernel (replace with your distro's package name)
sudo apt-get update && sudo apt-get install linux-image-7.5

# 2. Reboot into the new kernel
sudo reboot

# 3. Install Phoronix Test Suite (if not already present)
sudo apt-get install phoronix-test-suite

# 4. Run the dentry benchmark that ships with the suite
phoronix-test-suite benchmark dentry-refcount

# 5. Compare the result with the same test on the previous kernel
```

> **Warning:** Rebooting into a new kernel will affect all running services. Perform this on a non‑production system or schedule a maintenance window.

### Monitoring for contention  

Even without the new kernel, you can watch for dentry‑related lock contention:

```bash
# Install perf if not present
sudo apt-get install linux-tools-common linux-tools-generic

# Record a short trace while a heavy I/O workload runs
sudo perf record -e lock:contention_begin -a -- sleep 30

# Analyze the trace
sudo perf script | grep dentry | less
```

If you see many entries for `dentry->d_count` or related spinlocks, the system may be hitting the same scalability limits that the Linux 7.5 patches address.

### Tuning filesystem mount options  

Some filesystems provide options to reduce dentry pressure, such as `noatime` (skip updating access timestamps) or `dir_index` for ext4. While these do not replace the kernel‑level fix, they can mitigate the symptom:

```bash
# Example: mount with noatime
sudo mount -o remount,noatime /dev/sda1 /
```

Apply such options judiciously, testing for any side effects on applications that rely on accurate timestamps.

## Key takeaways  

- A late‑stage patch series merged into Linux 7.5 reworks dentry reference‑count handling, cutting contention and delivering up to **4.2×** faster metadata operations.  
- The improvement benefits any workload that performs many file or directory operations, especially on multi‑core servers.  
- Users can evaluate the change by booting a kernel from the 7.5 series and running the Phoronix dentry benchmark, or by inspecting lock contention with `perf`.  
- While waiting for the patch to land in your distribution, consider mount‑option tweaks and monitor dentry lock statistics to identify similar bottlenecks.  

Staying current with kernel releases is a practical way to keep your Linux systems performant and ready for the ever‑growing scale of modern workloads.
