---
title: "Hyperbox – A Fast, Self‑Hosted Email Client for Linux, macOS and Windows"
description: "An overview of Hyperbox, its cross‑platform design, privacy stance, installation options, and how users can adopt it securely."
date: 2026-12-26T02:47:35+00:00
category: "Tech Explained"
tags: ["email", "linux", "privacy", "cross\u2011platform", "rust"]
source_name: "github.com"
source_url: "https://github.com/daedlock/hyperbox"
image: "https://upload.wikimedia.org/wikipedia/commons/6/68/ThinkPad_T430_1vyrain_BIOS_-_Advanced_-_Intel_Smart_Connect_Technology_-_ISCT_Configured_%28power_acpi_network_lan_chipset_display%29.webp?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original"
image_alt: "ThinkPad T430 1vyrain BIOS - Advanced - Intel Smart Connect Technology - ISCT Configured (power acpi network lan chipset display)"
image_credit: "Vitaly Zdanevich"
image_credit_url: "https://commons.wikimedia.org/wiki/User:Vitaly_Zdanevich"
image_source_url: "https://commons.wikimedia.org/wiki/Special:Redirect/page/204484618"
image_license: "BY 4.0"
image_license_url: "https://creativecommons.org/licenses/by/4.0/"
draft: false
ai_assisted: true
model: "openai/gpt-oss-120b"
---
## What happened  

The open‑source project Hyperbox, hosted on GitHub, provides a native email client that runs on Linux, macOS and Windows. It aims to keep every mailbox in a single, calm window while offering a built‑in calendar and quick access to booking links. Unlike many modern clients that render messages in a browser engine, Hyperbox draws mail with **litehtml** directly on the GPU, a design choice that reduces resource usage and improves responsiveness.  

Hyperbox is written in Rust and uses Qt 6 (Quick and Multimedia modules) for its graphical layer. The build process is integrated with the Nix ecosystem: a flake builds the application from source, and users on NixOS can add it to their system configuration via `inputs.hyperbox.packages.${pkgs.system}.default`. For other Linux distributions, an AppImage is provided; on ARM hardware a beta aarch64 build is available. Windows users can run a portable ZIP archive without installing anything, while macOS receives native binaries for both Apple silicon and Intel.  

The client detects mail servers automatically from the user’s address, falling back to standard IMAP/SMTP when needed. If the domain publishes JMAP endpoints (via `/.well-known/jmap` or a `_jmap._tcp` DNS record), Hyperbox prefers JMAP, allowing a single persistent connection to handle mail, sending, and calendar sync without polling. Keyboard shortcuts are extensive and configurable, with preset schemes that mimic Superhuman, Gmail, or Thunderbird.  

Privacy is a core claim: the app never uploads message contents, addresses, subjects, search terms, folder names, attachment filenames, or URLs. Anonymous usage data—if enabled—only contains typed enum values that the server discards if unrecognised. Users can disable telemetry entirely via the UI or by setting `DO_NOT_TRACK=1` or `HYPERBOX_NO_ANALYTICS=1`.  

To support Gmail OAuth, Hyperbox underwent a CASA (Cloud Application Security Assessment) audit, a prerequisite for Google’s verification process. The audit is being funded by the maintainer and is still in progress, meaning Gmail access is currently limited to a small test group.  

## Why it matters  

### Cross‑platform consistency  

Many professionals juggle multiple devices and operating systems. Hyperbox’s “one calm window” philosophy means the same feature set and UI experience is available on a Linux workstation, a macOS laptop, or a Windows desktop. This reduces the learning curve when switching platforms and eliminates the need for separate client configurations.  

### Reduced reliance on web‑based rendering  

Most mainstream email apps embed a Chromium or WebKit engine to display HTML mail, which adds considerable memory and CPU overhead. By using litehtml and GPU‑accelerated drawing, Hyperbox stays lightweight, which is especially valuable on older hardware, low‑power laptops, or ARM devices where a full browser stack would be prohibitive.  

### Strong privacy posture  

Email is a high‑value target for surveillance. Hyperbox’s design keeps mail stored locally and explicitly avoids sending any identifiable content to its telemetry endpoint. For users wary of cloud‑based indexing or data‑mining services, this offers a tangible privacy advantage over clients that continuously sync metadata to remote servers.  

### JMAP support  

JMAP (JSON Mail Access Protocol) is a modern replacement for IMAP/SMTP that uses a single, push‑enabled connection. By automatically preferring JMAP when a provider advertises it, Hyperbox reduces network chatter, improves real‑time sync, and lowers battery consumption on laptops. Early adoption of JMAP also pushes providers toward more efficient APIs.  

### Open‑source and reproducible builds  

The Nix flake and AppImage distribution models give users deterministic builds that can be audited or reproduced. This aligns with the broader Linux community’s emphasis on transparency and mitigates supply‑chain risk.  

## What you can do  

### Install safely  

Below are the recommended, non‑destructive installation steps for each platform. Adjust the version placeholder (`<version>`) to the latest release you have verified from the GitHub releases page.  

#### Linux (x86_64) – AppImage  

```bash
# Download the latest AppImage (replace <version> accordingly)
wget https://github.com/daedlock/hyperbox/releases/download/<version>/hyperbox-<version>-linux-x86_64.AppImage

# Verify the SHA‑256 checksum (replace with the actual checksum from SHA256SUMS)
echo "expected_checksum  hyperbox-<version>-linux-x86_64.AppImage" | sha256sum -c -

# Make it executable
chmod +x hyperbox-<version>-linux-x86_64.AppImage

# Run it (it will install to your user directory)
./hyperbox-<version>-linux-x86_64.AppImage
```

> **Warning:** The `--uninstall` script (`sh -s -- --uninstall`) removes the user‑level installation only; it does not touch system files.  

If the AppImage fails to start, install `fuse3` (`sudo apt install fuse3` on Debian‑based systems) and ensure a keyring daemon is running if you use a tiling window manager.  

#### Linux (ARM64) – Beta AppImage  

Follow the same steps as above, but download the `linux-aarch64` build. It is marked as beta, so test on a non‑critical machine first.  

#### NixOS  

Add Hyperbox to your `flake.nix` inputs and include it in `environment.systemPackages`:

```nix
{
  inputs.hyperbox.url = "github:daedlock/hyperbox";
  # …
  environment.systemPackages = with pkgs; [
    inputs.hyperbox.packages.${pkgs.system}.default
  ];
}
```

Run `sudo nixos-rebuild switch` to apply.  

#### macOS (Apple silicon & Intel)  

Download the macOS universal binary from the releases page, mount the DMG, and drag the app to `/Applications`. No further steps are required.  

#### Windows (Portable)  

```powershell
# Download the ZIP (replace <version>)
Invoke-WebRequest -Uri "https://github.com/daedlock/hyperbox/releases/download/<version>/Hyperbox-<version>-windows-x86_64-Portable.zip" -OutFile "Hyperbox.zip"

# Extract
Expand-Archive -Path "Hyperbox.zip" -DestinationPath "$env:USERPROFILE\Hyperbox"

# Run
& "$env:USERPROFILE\Hyperbox\Hyperbox.exe"
```

The portable version writes its configuration to the user profile and does not modify the registry.  

### Harden your setup  

1. **Enable full‑disk encryption** – Since Hyperbox stores mail locally, encrypt the disk (LUKS on Linux, FileVault on macOS, BitLocker on Windows).  
2. **Use a dedicated keyring** – Store the application’s password or OAuth tokens in a system keyring (GNOME Keyring, macOS Keychain, Windows Credential Manager) rather than plain text.  
3. **Limit network exposure** – If you only need IMAP/SMTP, block outbound connections to unknown ports with a host‑based firewall (e.g., `ufw deny out to any port 443` except your mail provider).  
4. **Turn off telemetry** – Set `DO_NOT_TRACK=1` in your environment or toggle the option in Settings → General.  
5. **Regularly update** – On NixOS, `nix profile upgrade hyperbox` pulls the latest build. For other platforms, watch the GitHub releases page and replace the binary/AppImage.  

### Test JMAP connectivity  

If your provider advertises JMAP, you can confirm Hyperbox is using it by checking the log (accessible via `Settings → Advanced → Log`). Look for entries mentioning `/.well-known/jmap` or `_jmap._tcp`.  

## Key takeaways  

- **Hyperbox delivers a native, GPU‑accelerated email experience** across the three major desktop OSes, avoiding heavyweight browser engines.  
- **Local‑only storage and strict telemetry limits** make it a strong candidate for privacy‑conscious users.  
- **Automatic JMAP detection** reduces polling and improves real‑time sync where the protocol is available.  
- **Multiple installation paths** (AppImage, Nix flake, portable ZIP, native macOS binaries) let users choose the most reproducible or convenient method.  
- **Hardening steps**—disk encryption, keyring usage, firewall rules, and disabling analytics—are simple but essential to keep locally stored mail safe.  

By adopting Hyperbox, you gain a fast, cross‑platform email client that respects your data, leverages modern protocols, and fits neatly into a privacy‑first workflow.
