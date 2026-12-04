---
title: "Running a ThinkPad T480 on FreeBSD 15.1: A Practical Status Report"
description: "A detailed look at how a ThinkPad T480 operates under FreeBSD 15.1 with Xfce, covering hardware support, configuration tips, and why the setup remains a solid daily driver."
date: 2026-12-04T19:37:54+00:00
category: "Tech Explained"
tags: ["freebsd", "thinkpad", "laptop", "xfce", "hardware"]
source_name: "Lobsters"
source_url: "https://hofstede.it/the-t480-is-back-my-freebsd-151-laptop-from-boot-to-browser/"
image: "https://live.staticflickr.com/7112/7584026868_2c78524250_b.jpg"
image_alt: "My Workstation, 16-07-12"
image_credit: "Brett Jordan"
image_credit_url: "https://www.flickr.com/photos/55497864@N00"
image_source_url: "https://www.flickr.com/photos/55497864@N00/7584026868"
image_license: "BY 2.0"
image_license_url: "https://creativecommons.org/licenses/by/2.0/"
draft: false
ai_assisted: true
model: "openai/gpt-oss-120b"
---
## What happened  

A few months ago the author revived a ThinkPad T480 that had been sitting idle since a previous power‑tuning experiment. The notebook now runs FreeBSD 15.1‑RELEASE‑p4 with the Xfce 4.20 desktop. All everyday tasks – browsing with Firefox or Chromium, video playback, Zoom meetings, Bluetooth audio, Git signing with an OpenPGP smart‑card, and development work – function without noticeable issues.  

Key hardware components are supported natively: the four‑core Intel CPU, the integrated UHD 620 graphics (driven by the i915kms kernel module), and the Intel AX210 Wi‑Fi card (using the iwlwifi‑ax210 firmware). Power consumption measured with `powermon` shows an idle CPU‑package draw of roughly 3 W, confirming the laptop’s efficiency.  

The system’s configuration is split between a modest `/etc/rc.conf` for services and network settings, a `/boot/loader.conf` that tweaks the Intel display power‑well and PCI device handling, and a few Xorg snippets in `/usr/local/etc/X11/xorg.conf.d/`. The author also runs `seatd` to keep a Wayland session available, although the active desktop remains X11.  

Overall, the T480 proves to be a “perfectly usable” machine for typical productivity workloads, with the added benefit of FreeBSD’s stability and the ThinkPad’s renowned keyboard, port selection, and repairability.

## Why it matters  

### FreeBSD on mainstream laptops  

FreeBSD is often associated with servers, but recent improvements in driver support make it viable on mainstream laptops. The T480 example demonstrates that a relatively recent Intel platform can run a full desktop environment without resorting to custom kernel patches. This lowers the barrier for users who prefer the BSD licensing model or want a single OS for both servers and workstations.  

### Longevity of hardware  

ThinkPads are built for durability and easy maintenance. The T480’s keyboard, ports, and modular design continue to be assets years after release. Pairing such hardware with a stable OS like FreeBSD extends the usable life of the device, reducing electronic waste and saving the cost of a new laptop.  

### Power efficiency  

An idle draw of around 3 W is impressive for a laptop with a four‑core CPU and a discrete graphics chip present on the PCI bus (the MX150). By ensuring the integrated GPU handles the display and by applying the correct power‑well settings, the system avoids unnecessary power drain, which translates to longer battery life in real use.  

### Security and privacy  

FreeBSD’s base system includes a robust security model (capsicum, mandatory access control, securelevels). Running everyday tasks on this platform means you benefit from those protections without additional hardening steps. The author’s use of an OpenPGP smart‑card for Git commits also showcases a strong authentication workflow that can be replicated on any BSD system.  

## What you can do  

If you own a ThinkPad T480 (or a similar Intel‑based laptop) and want to try FreeBSD, follow these high‑level steps. Adjust paths and package names to match your exact release.

### 1. Install FreeBSD 15.1  

```sh
# Download the ISO from the official site and write it to a USB stick
# (use dd on Linux/macOS or Rufus on Windows)
sudo dd if=FreeBSD-15.1-RELEASE-amd64-disc1.iso of=/dev/sdX bs=4M status=progress && sync
```

> **Warning:** Ensure `/dev/sdX` points to the USB device, not your internal drive.

Boot from the USB, run the installer, and select the default `GENERIC` kernel – it already includes NVMe support needed for the T480’s SSD.

### 2. Set up the graphics stack  

1. Install the latest DRM kernel module and Intel firmware:  

   ```sh
   pkg install drm-latest-kmod intel-kernel-firmware
   ```  

2. Enable the i915kms module in `/etc/rc.conf`:  

   ```conf
   kld_list="i915kms"
   ```  

3. Add a minimal Xorg config to use the modesetting driver:  

   ```conf
   # /usr/local/etc/X11/xorg.conf.d/20-modesetting.conf
   Section "Device"
       Identifier "Intel Graphics"
       Driver "modesetting"
   EndSection
   ```  

4. Restart X or reboot.

### 3. Configure Wi‑Fi (AX210)  

1. Install the firmware package:  

   ```sh
   pkg install wifi-firmware-iwlwifi-kmod-ax210
   ```  

2. The package drops a small loader snippet in `/boot/loader.conf.d/`. Leave it untouched.  

3. Add the wireless interface to `rc.conf`:  

   ```conf
   ifconfig_wlan0="WPA SYNCDHCP"
   ```  

4. Create a wpa_supplicant configuration with your SSID and passphrase (store it in `/etc/wpa_supplicant.conf` with mode 0600).  

5. Enable the `wpa_supplicant` service:  

   ```sh
   sysrc wpa_supplicant_enable="YES"
   service wpa_supplicant start
   ```

### 4. Fine‑tune power management  

The author found the Intel display power‑well setting crucial for stable suspend/resume. Add the following line to `/boot/loader.conf`:  

```conf
i915.enable_psr=0
```  

(Replace the exact variable with the one that worked for your hardware; the author used a similar power‑well tweak.)  

For aggressive PCI power handling, the author used a custom policy file. If you wish to experiment, copy the default `/boot/defaults/loader.conf` entries to a new file and modify one option at a time, always keeping a boot environment (`beadm create`) before changes.

### 5. Install the desktop  

```sh
pkg install xfce xfce4-terminal thunar
```  

Enable the display manager (optional) or start X manually:  

```sh
echo 'exec startxfce4' >> ~/.xinitrc
startx
```  

### 6. Add auxiliary services  

- **seatd** – keeps a Wayland session ready:  

  ```sh
  pkg install seatd
  sysrc seatd_enable="YES"
  service seatd start
  ```  

- **Bluetooth** – for speakers or headsets:  

  ```sh
  pkg install bluez
  sysrc bluetoothd_enable="YES"
  service bluetoothd start
  ```  

- **OpenPGP smart‑card tools** – typically installed via Cargo:  

  ```sh
  pkg install rust cargo
  cargo install openpgp-card-tools
  ```  

  Place the binary in `~/.cargo/bin` and add it to your PATH.

### 7. Test and iterate  

After each change, reboot and verify the component works:

- `kldstat | grep i915` – confirms the graphics driver is loaded.  
- `ifconfig wlan0` – shows association details.  
- `powermon` – monitors power draw.  

If something breaks, roll back to the previous boot environment (`beadm list` and `beadm activate <env>`).  

## Key takeaways  

- **FreeBSD runs comfortably on a ThinkPad T480** with the stock `GENERIC` kernel, provided you install the appropriate DRM and firmware packages.  
- **Power‑well and PCI tweaks are optional but often necessary** for reliable suspend/resume on this model; apply them incrementally and keep a backup boot environment.  
- **The Intel UHD 620 integrated GPU is the preferred display driver**, even though the laptop also houses an MX150; using `i915kms` with the modesetting Xorg driver yields stable performance and low power usage.  
- **Wi‑Fi works out‑of‑the‑box with the AX210 firmware package**, and a simple `rc.conf` entry is enough to bring up a 5 GHz connection.  
- **The ThinkPad’s hardware durability pairs well with FreeBSD’s security and stability**, making the combination a long‑term solution for developers, writers, and anyone who values a reliable, privacy‑focused workstation.  

By following the outlined steps and respecting the author’s cautionary notes—especially around loader.conf modifications—you can replicate a solid FreeBSD desktop on your own T480 or similar Intel laptop. The result is a quiet, efficient, and secure machine that feels “uninteresting” only in the best possible way: it simply works.
