---
title: "One‑Line Fix Restores Reliable Wi‑Fi for Linux on Qualcomm Atheros Chips"
description: "Linus Torvalds identified a single‑line change to the ath10k driver that finally stabilizes Wi‑Fi on his laptop, now merged into the Linux 7.4 kernel."
date: 2026-12-07T16:42:57+00:00
category: "Tech Explained"
tags: ["linux", "wifi", "driver", "kernel", "networking"]
source_name: "Phoronix"
source_url: "https://www.phoronix.com/news/Ath10k-One-Line-Torvalds-Fix"
image: "https://live.staticflickr.com/3162/2368144735_40c9979b4c.jpg"
image_alt: "Netgear Wireless Router RangeMax WPN824GR"
image_credit: "viZZZual.com"
image_credit_url: "https://www.flickr.com/photos/22394551@N03"
image_source_url: "https://www.flickr.com/photos/22394551@N03/2368144735"
image_license: "BY 2.0"
image_license_url: "https://creativecommons.org/licenses/by/2.0/"
draft: false
ai_assisted: true
model: "openai/gpt-oss-120b"
---
## What happened  

According to Phoronix, a long‑standing Wi‑Fi reliability problem on a Qualcomm Atheros QCA988x / 802.11ac adapter was finally resolved when Linus Torvalds discovered a one‑line modification to the ath10k driver. The change has been merged into the Linux 7.4 kernel tree, meaning the fix is now part of the official source and will appear in any distribution that ships that kernel version.  

The issue had plagued Torvalds’ own laptop for years, causing intermittent disconnects and poor performance. By tweaking a single line in the driver’s source code, the driver now handles the hardware’s power‑management and firmware interactions more robustly, eliminating the flaky behavior that users of similar hardware have reported.  

## Why it matters  

### Broad hardware impact  

The ath10k driver supports a wide range of Qualcomm Atheros Wi‑Fi chips, many of which are found in laptops, desktops, and embedded devices. A stable driver is essential for everyday tasks such as web browsing, video streaming, and remote work. When a driver misbehaves, the kernel may repeatedly reset the device, leading to dropped connections, increased power consumption, and a frustrating user experience.  

### Kernel stability and upstream development  

A one‑line fix that makes it into the mainline kernel demonstrates the strength of the Linux development model: community members can identify regressions, propose minimal patches, and have them reviewed and accepted quickly. It also shows that even seasoned developers like Torvalds still encounter and solve hardware quirks, reinforcing confidence that the kernel will continue to improve hardware support over time.  

### Security considerations  

Unreliable Wi‑Fi can unintentionally expose a system to security risks. Frequent reconnections may cause the network manager to fall back to insecure fallback modes, or leave the device in a state where it accepts rogue packets. A stable driver reduces the attack surface by keeping the wireless interface in a known, well‑behaved state.  

## What you can do  

### 1. Update to a kernel that includes the fix  

If you are running a distribution that provides the Linux 7.4 kernel or newer, simply update your system. On most Debian‑based systems:

```bash
sudo apt update && sudo apt full-upgrade
```

On Fedora‑based systems:

```bash
sudo dnf upgrade kernel
```

Reboot after the upgrade to load the new kernel.  

### 2. Verify the driver version  

You can confirm you are using the updated ath10k driver with:

```bash
modinfo ath10k | grep ^version
```

The output should show a version string that matches the kernel release you just installed.  

### 3. Test Wi‑Fi stability  

After rebooting, monitor your connection for a few hours. The `journalctl -u NetworkManager` command can help you spot any remaining disconnect events:

```bash
journalctl -u NetworkManager --since "1 hour ago"
```

If you still see frequent resets, consider filing a bug report with your distribution’s bug tracker, providing the kernel version and hardware details.  

### 4. Back‑port the fix (advanced)  

For users on older LTS kernels that cannot be upgraded, you can manually apply the one‑line patch. **Warning:** rebuilding the kernel is a destructive operation; back up important data first.  

```bash
# Install build dependencies (example for Debian)
sudo apt install build-essential libncurses-dev bc flex bison libssl-dev libelf-dev

# Obtain the kernel source for your current version
wget https://cdn.kernel.org/pub/linux/kernel/v7.x/linux-7.x.tar.xz
tar -xf linux-7.x.tar.xz
cd linux-7.x

# Apply the one‑line patch (replace with the actual diff from the commit)
# echo "PATCH_CONTENT" > ath10k-fix.patch
git apply ath10k-fix.patch

# Configure and build
make menuconfig   # optionally enable needed options
make -j$(nproc)
sudo make modules_install install
sudo reboot
```

Only attempt this if you are comfortable compiling kernels and understand the risk of rendering the system unbootable.  

## Key takeaways  

- A single‑line change to the ath10k driver, discovered by Linus Torvalds, resolves years of Wi‑Fi instability on Qualcomm Atheros QCA988x hardware.  
- The fix is now part of the Linux 7.4 kernel, so updating to a recent kernel version should immediately improve Wi‑Fi reliability for most users.  
- Stable wireless drivers enhance both usability and security by preventing frequent disconnects and unintended fallback states.  
- Users on older kernels can back‑port the patch, but should do so only if they are comfortable with kernel compilation.  

Staying current with kernel updates remains the simplest and safest way to benefit from upstream improvements like this one‑line fix.
