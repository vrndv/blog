---
title: "Running Windows NT 4.0 on a PlayStation 2 – A Technical Deep‑Dive"
description: "A hobbyist built custom firmware to boot Windows NT 4.0 on the PS2’s MIPS‑based hardware, revealing quirks of the console’s architecture."
date: 2026-12-30T22:41:19+00:00
category: "Tech Explained"
tags: ["windows", "ps2", "mips", "firmware", "retrocomputing"]
source_name: "Hackaday"
source_url: "https://hackaday.com/2026/12/30/can-you-imagine-a-more-exciting-ps2-game-than-windows-nt/"
draft: false
ai_assisted: true
model: "openai/gpt-oss-120b"
---
## What happened  

A hobbyist known as Ricardo managed to get Windows NT 4.0 Workstation to start on a PlayStation 2. The console’s CPU, the EmotionEngine, is a MIPS‑derived processor, but it lacks several instructions and uses a different register and interrupt layout than the MIPS4000 family that Microsoft originally targeted. To bridge that gap, Ricardo wrote a small piece of firmware that sits between the hardware and the operating system.  

The firmware pretends to be an ARC BIOS – the standard boot interface for MIPS machines – and intercepts the missing op‑codes and mismatched register accesses. By emulating the expected MIPS4000 behaviour, the unmodified NT 4.0 binary can run without source‑level patches.  

Because the PS2 splits its responsibilities between the main EmotionEngine and a secondary I/O Processor (another MIPS core), the firmware also had to expose the I/O core to Windows so that device drivers could communicate with the console’s hardware (graphics, audio, USB, etc.). The result is a functional, though limited, Windows NT environment that boots directly from the console’s disc drive.  

All of the code and build instructions are hosted on GitHub, and the only prerequisites are a working PS2 console and a legitimate copy of Windows NT 4.0 Workstation.

## Why it matters  

### 1. Shows the flexibility of legacy OSes  
Windows NT was designed with a clean hardware abstraction layer, which allowed Microsoft to compile the same kernel for several RISC platforms in the 1990s. Ricardo’s project demonstrates that, with a thin compatibility shim, that same kernel can still be coaxed onto hardware it never officially supported.  

### 2. Highlights the quirks of the PS2’s “dual‑core” design  
Most retro‑console enthusiasts think of the PS2 as a single‑processor machine, but the presence of an independent I/O Processor means any OS must handle two distinct address spaces and interrupt controllers. Understanding this split is valuable for anyone attempting to run non‑gaming software on the console.  

### 3. Reinforces the value of open firmware  
By providing a BIOS‑compatible layer, Ricardo avoided the need to recompile or reverse‑engineer the Windows kernel itself. This approach is a reminder that a well‑written firmware layer can extend the life of old hardware without invasive modifications.  

### 4. Encourages preservation of computing history  
Running a 1990s workstation OS on a 2000‑era game console creates a tangible link between two eras of personal computing. It gives hobbyists a playground for exploring legacy software, driver development, and low‑level debugging in a safe, isolated environment.  

## What you can do  

### Get the necessary files  

1. **A PlayStation 2** – any model with a functioning disc drive will work.  
2. **Windows NT 4.0 Workstation ISO** – you must own a legitimate copy.  

### Build and install the firmware  

> **Warning:** The steps below write to the PS2’s memory card and may overwrite existing data. Back up any important saves first.

```bash
# Clone the repository
git clone https://github.com/ricardo/ps2-nt4-firmware.git
cd ps2-nt4-firmware

# Install required toolchain (example for Ubuntu)
sudo apt-get update
sudo apt-get install build-essential gcc-mipsel-linux-gnu

# Build the firmware image
make clean && make

# The result is ps2_nt4.bin
```

Copy `ps2_nt4.bin` to a FAT‑formatted memory card using a standard card reader.  

### Booting the OS  

1. Insert the memory card into the PS2’s slot.  
2. Insert a disc containing the Windows NT 4.0 installation media.  
3. Power on the console; the custom firmware will execute, present an ARC BIOS screen, and then launch the NT bootloader.  

From there you can follow the usual Windows installation prompts, keeping in mind that driver support will be limited to the emulated hardware provided by the firmware.

### Useful follow‑up steps  

- **Network access** – The firmware includes a minimal Ethernet driver. Configure TCP/IP inside Windows as you would on any legacy machine.  
- **File sharing** – Set up a simple SMB share on a modern PC and mount it from NT to transfer files.  
- **Experiment with classic games** – Ports of DOOM and Wolfenstein 3D have been compiled for this setup; they run as native Windows applications.  

## Key takeaways  

- **Legacy OSes can survive on unexpected hardware** when a thin compatibility layer handles missing instructions and divergent register sets.  
- **The PS2’s dual‑core architecture** requires special handling; the I/O Processor must be exposed to the OS for driver communication.  
- **Custom firmware (ARC BIOS) is the linchpin** that makes the boot process possible without modifying the original Windows binaries.  
- **Preservation projects benefit from open tooling** – the entire build chain is publicly available, allowing anyone to replicate or extend the work.  

By exploring this project, readers gain insight into low‑level system integration, the importance of hardware abstraction, and the joy of reviving vintage platforms for modern curiosity.
