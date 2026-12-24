---
title: "Linux 7.5 Introduces SPI Crash Dumps for Faster Post‑Panic Analysis"
description: "The upcoming Linux 7.5 kernel adds support for writing panic‑time data to SPI flash, helping developers capture critical state without a full system crash dump."
date: 2026-12-24T12:10:51+00:00
category: "Linux"
tags: ["linux", "kernel", "debugging", "spi", "panic"]
source_name: "Phoronix"
source_url: "https://www.phoronix.com/news/Linux-7.5-SPI"
image: "https://live.staticflickr.com/6093/6311166939_6e4beac016.jpg"
image_alt: "Home Media Server Mods - Lennie Moore & Jim Wiggins's Accordian ITX"
image_credit: "viagallery.com"
image_credit_url: "https://www.flickr.com/photos/15932083@N05"
image_source_url: "https://www.flickr.com/photos/15932083@N05/6311166939"
image_license: "BY 2.0"
image_license_url: "https://creativecommons.org/licenses/by/2.0/"
draft: false
ai_assisted: true
model: "openai/gpt-oss-120b"
---
## What happened  

According to Phoronix, development work on the Linux 7.5 kernel includes a new debugging feature that can write arbitrary data to SPI (Serial Peripheral Interface) flash memory when the kernel experiences a panic. The change is part of a broader set of improvements that also make Dynamic Debug faster and ensure kernel stack traces contain richer information by default.  

When a panic occurs, the kernel normally halts the system and may output a crash log to the console or a serial port, but the information can be lost if the machine powers off or the console is not captured. By streaming a small, configurable snapshot of memory or diagnostic structures to an attached SPI chip, engineers can retrieve that data after the system restarts, even on headless or embedded platforms where traditional logging is impractical.  

## Why it matters  

### Persistent crash data on embedded devices  

Many ARM‑based boards, IoT gateways, and industrial controllers rely on a tiny SPI flash chip for firmware storage. These devices often run without a monitor, keyboard, or network console, making post‑mortem analysis difficult. A panic‑time dump stored locally means developers can pull the flash chip, or read it over a simple SPI interface, and examine exactly what the kernel saw at the moment of failure.  

### Faster root‑cause identification  

Dynamic Debug and more informative stack traces already reduce the time spent reproducing bugs. Adding a persistent dump completes the picture: instead of guessing which registers or memory regions were corrupted, engineers have a concrete snapshot. This can cut debugging cycles dramatically, especially for hard‑to‑reproduce race conditions or hardware‑specific failures.  

### Minimal impact on production workloads  

Because the dump is written only during a panic, normal operation incurs no overhead. The SPI interface is typically low‑speed, so the kernel writes a modest amount of data (a few kilobytes) before halting. This design keeps the feature safe for production deployments where performance and power consumption are critical.  

## What you can do  

### 1. Verify SPI support on your hardware  

Most modern SoCs expose an SPI controller that the kernel can drive. Check the device tree or BIOS/UEFI settings to confirm that the flash chip is enumerated as an `spi-flash` node.  

```bash
# List SPI devices recognized by the kernel
dmesg | grep -i spi
```  

If you see a line mentioning `spi-flash` or a specific chip model, the kernel already knows about it.  

### 2. Enable the feature in the kernel configuration  

The SPI panic dump is gated behind a kernel config option (e.g., `CONFIG_SPI_PANIC_DUMP`). When building Linux 7.5 or later, enable it:  

```bash
make menuconfig
# Navigate to:
#   Kernel hacking  --->
#       [*] Enable SPI panic dump support
```  

Recompile and install the new kernel as usual.  

### 3. Choose what to dump  

The kernel provides a sysfs interface to select which memory regions or structures are written on panic. Typical choices include:  

* `panic_dump_enable` – turn the feature on/off.  
* `panic_dump_size` – limit the amount of data (default is a few kilobytes).  
* `panic_dump_regions` – specify address ranges or kernel symbols.  

Example:  

```bash
# Enable the dump
echo 1 > /sys/kernel/debug/spi_panic_dump/enable

# Limit to 8 KB
echo 8192 > /sys/kernel/debug/spi_panic_dump/size

# Dump the stack trace and register set
echo "stack,regs" > /sys/kernel/debug/spi_panic_dump/regions
```  

> **Warning**: Modifying these files only affects future panics. Changing them does not write to the SPI chip immediately.  

### 4. Test the mechanism safely  

Before relying on the feature in production, provoke a controlled panic on a test board. The simplest method is to trigger a kernel oops that escalates to a panic:  

```bash
# WARNING: This will crash the system!
echo c > /proc/sysrq-trigger
```  

After the board restarts, read back the flash contents. Many boards expose the SPI flash via `/dev/mtdX` or a similar character device.  

```bash
# Example read (adjust device name as needed)
dd if=/dev/mtd0 bs=1k count=8 of=panic_dump.bin
hexdump -C panic_dump.bin | less
```  

Inspect the output for the expected stack trace or custom data you configured.  

### 5. Integrate into your debugging workflow  

Store the dump files alongside other crash logs (e.g., `dmesg`, `journalctl`) in your bug‑tracking system. If you maintain a custom kernel module, you can add a small routine that writes module‑specific state to the panic dump buffer via the provided kernel API.  

## Key takeaways  

* Linux 7.5 adds a kernel‑level hook that writes a configurable snapshot to SPI flash when a panic occurs.  
* The feature is especially valuable for headless or embedded systems where traditional console logging is unavailable.  
* Enabling it requires a kernel config flag and optional sysfs tuning; it incurs no runtime overhead.  
* Test the dump on a non‑production board, then incorporate the resulting files into your post‑mortem analysis process.  

By leveraging persistent SPI crash dumps, developers can capture the exact kernel state at the moment of failure, turning a silent crash into actionable data and shortening the time it takes to ship stable, reliable Linux builds for the ever‑growing ecosystem of embedded devices.
