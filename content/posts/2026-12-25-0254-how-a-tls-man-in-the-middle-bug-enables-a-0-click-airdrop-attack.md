---
title: "How a TLS Man‑in‑the‑Middle Bug Enables a 0‑Click AirDrop Attack"
description: "A recent Apple TLS vulnerability can be chained to deliver a fully automated 0‑click AirDrop exploit, even when the device is set to “Contacts Only”."
date: 2026-12-25T02:54:59+00:00
category: "Cybersecurity"
tags: ["ios", "airdrop", "tls", "zero\u2011click", "detection"]
source_name: "calif.io"
source_url: "https://calif.io/research/airdrop"
image: "https://live.staticflickr.com/918/42796087464_45e9cf99d7.jpg"
image_alt: "Home Automation - Credit to https://electrosawhq.com/"
image_credit: "MarkMoz1980"
image_credit_url: "https://www.flickr.com/photos/141392195@N02"
image_source_url: "https://www.flickr.com/photos/141392195@N02/42796087464"
image_license: "BY 2.0"
image_license_url: "https://creativecommons.org/licenses/by/2.0/"
draft: false
ai_assisted: true
model: "openai/gpt-oss-120b"
---
## What happened  

According to Calif, researchers discovered that a TLS‑related bug fixed by Apple (identified as CVE‑2026‑114015) can be abused far beyond simple traffic sniffing. The flaw lets an attacker act as a man‑in‑the‑middle (MITM) for TLS connections and manipulate the certificate chain that the operating system receives.  

The team at Calif examined the code change in **libboringssl.dylib**, a library that bridges Google’s BoringSSL implementation with Apple’s networking frameworks. The only altered function, `boringssl_helper_copy_certificates_from_CRYPTO_BUFFERs`, previously tolerated a malformed leaf certificate by silently shifting the next certificate into the leaf position. The patch makes a parse failure at position 0 fatal, but only after the library has already used the original leaf certificate.  

By feeding a specially crafted certificate sequence, the attacker can cause the system to treat a malicious certificate as trusted for the duration of the connection. Calif demonstrated a complete five‑step chain on an iPhone 18 Pro running iOS 27.3 with AirDrop set to “Contacts Only”.  

1. **Network injection** – A laptop on the same Wi‑Fi network performs the TLS MITM, delivering the malformed certificate chain.  
2. **AirDrop trigger** – The iPhone receives an AirDrop request containing a PDF “Christmas card”. No user interaction is required; the phone’s UI shows a harmless‑looking snow animation that is actually code execution.  
3. **First-stage exploit** – The malformed certificate causes the system to load a malicious payload hidden in the AirDrop metadata.  
4. **Second‑stage exploits** – Calif’s own iOS 27.3 exploits (not disclosed in the blog) take over the kernel and sandbox.  
5. **Full compromise** – The attacker gains code execution without the victim ever tapping the screen or opening the document.  

The chain turns what would normally be a “1‑click” PDF exploit into a true 0‑click attack, because the initial AirDrop acceptance is automatically granted by the TLS bug’s certificate handling.  

## Why it matters  

### 0‑click attacks are dangerous  
Zero‑click exploits are the most potent class of mobile attacks because they require no user action. Traditional phishing or malicious attachment attacks depend on the victim opening a file or clicking a link. In a 0‑click scenario, the attacker can compromise a device simply by being on the same network or by sending a broadcast AirDrop request.  

### AirDrop is widely used and often trusted  
AirDrop’s “Contacts Only” mode is meant to restrict transfers to known people, but the TLS bug bypasses that trust model. Even if a user never adds the attacker’s Apple ID to their contacts, the device will still accept the transfer because the underlying TLS handshake is subverted.  

### The bug lives in a low‑level crypto library  
BoringSSL is a core component of many Apple networking stacks. A flaw in its certificate‑parsing glue code can affect any app that relies on `Network.framework` or `Security.framework`, not just AirDrop. This broad attack surface means that similar 0‑click chains could be crafted for other services that accept network‑delivered data.  

### Patch timing and version fragmentation  
Apple released a patch for the TLS bug shortly after its discovery, but many devices remain on older firmware. The iOS 27.3 version used in the demo is a pre‑release build; however, the underlying library change is present in the public release series. Devices that have not applied the update remain vulnerable to the MITM step, which is the only prerequisite for the full chain.  

## What you can do  

### 1. Update your device immediately  
The most effective mitigation is to install Apple’s security update that addresses CVE‑2026‑114015. On iOS, go to **Settings → General → Software Update** and apply the latest version.  

### 2. Restrict AirDrop to “Receiving Off” when not needed  
If you rarely use AirDrop, set it to **Receiving Off**. This eliminates the attack vector entirely, because the device will ignore incoming requests regardless of TLS state.  

### 3. Monitor network traffic for suspicious TLS handshakes  
The MITM step can be detected by looking for unusual certificate chains in your logs. Calif provides Indicators of Compromise (IoCs) that can be added to unified logging or `sysdiagnose`. Example patterns include:  

```bash
# Example: grep for malformed certificate lengths in syslog
grep -i "boringssl_helper_copy_certificates" /var/log/system.log
```  

> **Warning** – The command above only reads logs; it does not modify the system.  

### 4. Deploy a trusted Wi‑Fi environment  
Use WPA3‑Enterprise or a VPN for all traffic on networks you control. Encrypted tunnels prevent a local attacker from performing the TLS MITM.  

### 5. Enable “Ask to Join” for AirDrop  
When AirDrop is set to **Contacts Only**, the UI still prompts “Accept?” for unknown senders. Switching to **Ask to Join** forces a manual confirmation, adding a second layer of user awareness.  

### 6. Harden the device with mobile‑device‑management (MDM) policies  
If you manage iOS devices in an organization, enforce the following MDM settings:  

```xml
<key>AirDropRestriction</key>
<true/>
<key>RequireEncryptedNetwork</key>
<true/>
```  

These policies disable AirDrop entirely and require encrypted Wi‑Fi, respectively.  

## Key takeaways  

- A TLS MITM bug in Apple’s BoringSSL glue code can be leveraged to subvert certificate validation, enabling a 0‑click AirDrop exploit even with “Contacts Only” enabled.  
- The attack chain consists of a network‑level MITM, an automatic AirDrop acceptance, and subsequent iOS‑specific exploits that grant code execution without user interaction.  
- Updating iOS to the version that contains Apple’s patch is the single most important step to close the MITM vector.  
- Reducing AirDrop exposure, monitoring for abnormal TLS parsing logs, and using encrypted network configurations provide defense‑in‑depth against similar future chains.  
- Organizations should consider MDM policies that disable AirDrop or enforce strict network encryption to mitigate the risk on managed devices.  

Staying current with security patches and being mindful of the default trust assumptions built into mobile OSes are essential practices for protecting against the increasingly sophisticated 0‑click attack techniques emerging today.
