---
title: "Playing Quake Over a Handheld SDR: Inside the FART Protocol"
description: "A hobbyist turned a LinHT software‑defined radio into a TCP/IP network, achieving 160 km links and modest data rates for gaming and more."
date: 2026-11-28T22:41:00+00:00
category: "Tech Explained"
tags: ["sdr", "ham-radio", "networking", "linux", "open-source"]
source_name: "Hackaday"
source_url: "https://hackaday.com/2026/11/28/farting-packets-over-the-mountains-with-linht-sdr/"
image: "https://upload.wikimedia.org/wikipedia/commons/1/17/Harris_RV-5800V-HH_Handheld_Radio.jpg"
image_alt: "Harris RV-5800V-HH Handheld Radio"
image_credit: "RoyKabanlit"
image_credit_url: "https://commons.wikimedia.org/wiki/User:RoyKabanlit"
image_source_url: "https://commons.wikimedia.org/w/index.php?curid=49397352"
image_license: "BY-SA 4.0"
image_license_url: "https://creativecommons.org/licenses/by-sa/4.0/"
draft: false
ai_assisted: true
model: "openai/gpt-oss-120b"
---
## What happened  

According to Hackaday, a Linux enthusiast repurposed a LinHT handheld software‑defined radio (SDR) to run a custom TCP/IP‑based transport called **Fast Amateur Radio Transport** (FART). The LinHT’s built‑in SX1255 chip is not a Wi‑Fi device, so the author wrote his own packet‑layer protocol that presents the radio to a laptop as a regular USB network adapter.  

The modem can operate on two channel widths: a 25 kHz narrowband mode delivering roughly 14–88 kbit/s, and a 110 kHz wideband mode reaching about 142–400 kbit/s. In a field test across the Czech‑Austrian border, two handhelds equipped with 2 W transmit power and Yagi antennas established a link over **161.7 km**. Initial attempts to run Quake III over the link suffered from latency, but later revisions added multi‑packet handling and priority queues, making the connection fast enough for interactive play.  

The developer plans to open‑source the FART code and also provide a Raspberry Pi‑compatible version using the SX1255 HAT, extending the solution beyond the LinHT hardware.

## Why it matters  

### Re‑using amateur radio for IP networking  

Amateur radio bands have long been a playground for digital modes, but most hobbyists rely on specialized protocols (e.g., FT8, PSK31). Turning a ham‑band SDR into a generic IP endpoint blurs the line between “radio” and “network.” This approach lets any existing Linux networking stack—routing, firewalls, VPNs—run unchanged over a radio link.  

### Low‑cost, long‑range connectivity  

A handheld SDR, a modest 2 W transmitter, and a pair of Yagi antennas achieved a 160 km link without any commercial microwave or cellular infrastructure. For remote field stations, disaster‑response teams, or hobbyist mesh networks, this demonstrates a viable, inexpensive backhaul option when conventional links are unavailable.  

### Real‑time applications on narrow channels  

Even at sub‑megabit speeds, the protocol can support interactive traffic such as multiplayer gaming, voice chat, or telemetry. The fact that the author could get Quake III to run (albeit with some lag) shows that latency‑sensitive workloads are possible with careful packet scheduling.  

### Open‑source potential  

Releasing the code invites community audit, security hardening, and feature extensions (e.g., encryption, error correction). It also provides a reference implementation for anyone wanting to experiment with IP over amateur bands, fostering education and innovation.

## What you can do  

### 1. Build a similar SDR‑IP bridge  

If you have a Raspberry Pi and an SX1255 HAT (or any compatible SDR front‑end), you can experiment with the same concept. The general steps are:

```bash
# Install required packages (Debian/Ubuntu example)
sudo apt update
sudo apt install git build-essential libusb-1.0-0-dev python3-pip

# Clone the (future) FART repository – replace with actual URL when released
git clone https://github.com/example/fart-sdr.git
cd fart-sdr

# Build the modem driver
make

# Install the driver as a USB network interface
sudo make install
```

> **Warning:** The above commands assume a typical build system. Review any `make install` scripts before running them to avoid unintended system changes.

### 2. Configure a narrowband channel  

Set the SDR to a 25 kHz channel in the 70 cm amateur band (you must hold a valid amateur radio license to transmit). Example using `sox`‑style utilities (replace with the actual toolchain):

```bash
# Set frequency to 433.500 MHz, 25 kHz bandwidth, 2 W output
sdrctl set-freq 433500000
sdrctl set-bw 25000
sdrctl set-power 2
```

### 3. Test the network interface  

Once the driver loads, a new network interface (e.g., `fart0`) appears. Bring it up and ping a remote node:

```bash
sudo ip link set fart0 up
sudo ip address add 10.0.0.1/24 dev fart0

# On the remote side, assign 10.0.0.2/24
ping 10.0.0.2 -c 5
```

A successful ping confirms that IP packets are traversing the radio link.

### 4. Harden the link  

Because the radio medium is open, consider adding:

- **Encryption:** Use a VPN (e.g., WireGuard) over the FART interface to protect payloads.  
- **Error correction:** Enable forward error correction (FEC) if the driver supports it, improving reliability in marginal conditions.  
- **Rate limiting:** Configure `tc` (traffic control) to avoid saturating the narrow channel and causing excessive retransmissions.

```bash
# Simple WireGuard example (keys omitted)
wg genkey | tee privatekey | wg pubkey > publickey
# ... configure wg0 with the FART interface as the underlying device
```

### 5. Join the community  

Watch the upcoming open‑source release, contribute patches, or share your own field test results. Engaging with the amateur radio and SDR forums can provide valuable feedback on antenna designs, power management, and regulatory compliance.

## Key takeaways  

- **FART** turns a handheld LinHT SDR into a generic IP network adapter, enabling TCP/IP traffic over the 70 cm amateur band.  
- Data rates range from **tens to a few hundred kilobits per second**, sufficient for low‑latency interactive applications with proper packet scheduling.  
- A **161 km** link was demonstrated using modest 2 W transmitters and Yagi antennas, highlighting the potential for low‑cost, long‑range connectivity in remote or emergency scenarios.  
- The upcoming open‑source release will let anyone with compatible hardware (LinHT or Raspberry Pi + SX1255) experiment, while security best practices (encryption, FEC) remain essential.  

By merging traditional ham radio hardware with modern Linux networking, this project illustrates a creative path toward resilient, community‑driven communications.
