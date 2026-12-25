---
title: "Lazarus Group’s New BLINDINGCAN Variant Uses Modern Crypto and Stealth Techniques"
description: "A freshly observed BLINDINGCAN backdoor, linked to Lazarus, shows rewritten code, stronger encryption, and novel persistence tricks, highlighting evolving threats to Windows environments."
date: 2026-12-25T11:58:42+00:00
category: "Cybersecurity"
tags: ["lazarus", "backdoor", "windows", "encryption", "persistence"]
source_name: "The Hacker News"
source_url: "https://thehackernews.com/2026/12/lazarus-deploys-rewritten-blindingcan.html"
image: "https://upload.wikimedia.org/wikipedia/commons/5/5a/Extlink_for_End-user_Computer_Security_book_-B5.svg"
image_alt: "Extlink for End-user Computer Security book -B5"
image_credit: "MarkJFernandes"
image_credit_url: "https://commons.wikimedia.org/w/index.php?title=User:MarkJFernandes&action=edit&redlink=1"
image_source_url: "https://commons.wikimedia.org/w/index.php?curid=89177319"
image_license: "CC0 1.0"
image_license_url: "https://creativecommons.org/publicdomain/zero/1.0/deed.en/"
draft: false
ai_assisted: true
model: "openai/gpt-oss-120b"
---
## What happened  

According to The Hacker News, researchers have uncovered a freshly compiled version of the BLINDINGCAN remote‑access trojan that was employed by the North Korea‑affiliated Lazarus Group against a target in Japan in late 2026. While the command language and response structures remain compatible with earlier releases, the binary itself has been rebuilt from the ground up. The new build swaps out legacy cryptographic primitives for X25519 key exchange and ChaCha20 stream encryption, adds LZMA compression for data payloads, and relies on libcurl for network transport instead of the older WinINet stack.  

The malware is delivered as a 64‑bit DLL that is first loaded by a lightweight “stager” component running under the guise of the legitimate Windows process *svchost.exe*. The stager registers itself as a Windows service belonging to the privileged *netsvcs* group, then contacts a command‑and‑control (C2) server over HTTPS POST requests. If the primary C2 endpoint fails to answer after a series of attempts, the stager falls back to the system’s proxy configuration before retrying, ensuring resilience against simple network blocks.  

Once the stager establishes a connection, it downloads the full BLINDINGCAN payload, identified in the analysis as the “Core” module. This core component expands the command set to include file system navigation, process manipulation, DLL injection, token adjustment, and the ability to host additional plug‑ins. Unlike its predecessor, the core uses native Windows API calls directly rather than relying on the exported functions of *ntdll.dll*, making its behavior harder to spot with conventional API‑monitoring tools.  

For persistence, the backdoor can operate in two ways. In the default scenario it creates a new Windows service under the *netsvcs* group, guaranteeing execution at boot. Alternatively, the DLL can be registered as a Local Security Authority (LSA) security package. In that mode, Windows loads the malicious DLL during the startup of *lsass.exe*, and the registration is stored under the registry key `HKLM\SYSTEM\CurrentControlSet\Control\Lsa`.  

The latest sample also drops three DLL “sideloader” files into seemingly innocuous directories named *OpenAI*, *DnsCache*, and *LINE*. Two of these files—named *wininet.dll* and *sspicli.dll*—contain code that decrypts an embedded payload called *dotnet.dll* using ChaCha20. The third loader in the *LINE* folder uses AES‑256‑CBC for decryption, though the analysis notes that the captured file is truncated, leaving the decryption key and some import names missing.  

Overall, the campaign continues the Lazarus Group’s long‑standing “Operation Dream Job” playbook: phishing emails that masquerade as job offers, delivery of malicious documents, and deployment of a versatile backdoor capable of full system control.

## Why it matters  

### Evolution of a known tool  
BLINDINGCAN has been observed in the wild for several years, but this rewrite demonstrates that threat actors are willing to invest significant development effort to keep their tools relevant. By moving to modern cryptographic algorithms (X25519 and ChaCha20) the group mitigates the risk of traffic analysis and decryption by defenders who might have built signatures around older encryption schemes.  

### Improved stealth  
Using libcurl for HTTP communications and native API calls reduces the reliance on well‑known Windows libraries that are frequently monitored by endpoint detection and response (EDR) solutions. Direct Native API usage can bypass hooks placed on higher‑level functions, making behavioural detection more challenging.  

### Resilient C2 logic  
The fallback to system proxy settings after repeated failed attempts gives the malware a higher chance of reaching its C2 even in tightly filtered environments. This adaptive networking behavior is a hallmark of more sophisticated actors and underscores the need for deep packet inspection and outbound proxy monitoring.  

### Multiple persistence paths  
Registering as an LSA security package is a less common persistence technique that blends into core OS components. Because LSA runs with high privileges and is loaded early in the boot process, malicious code placed there can survive many conventional removal attempts, including service deletion.  

### Credential‑focused payloads  
The sideloaded DLLs that decrypt additional payloads suggest a modular approach: the initial backdoor stays small, while the real “weaponized” components are fetched and decrypted on‑demand. This reduces the initial file size and may evade size‑based heuristics.  

For organizations that rely on Windows workstations and servers, especially those that handle sensitive data or have connections to East Asian markets, the presence of such a backdoor represents a direct route for espionage, data exfiltration, and lateral movement.

## What you can do  

### Harden email gateways and user awareness  

* **Block macro‑enabled Office files** from unknown senders.  
* **Enable attachment sandboxing** to detonate potentially malicious documents in a controlled environment.  
* **Conduct regular phishing simulations** to keep staff alert to job‑offer scams.  

### Strengthen endpoint defenses  

1. **Deploy an EDR solution** that monitors for unusual service creation, especially under the *netsvcs* group.  
2. **Enable Windows Defender Credential Guard** and **LSA protection** to limit the ability of malicious DLLs to register as security packages.  

```powershell
# Enable LSA protection (requires admin)
Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\Lsa" -Name "RunAsPPL" -Value 1
```

> **Warning:** Changing registry values can affect system stability. Test on a non‑production machine first.  

3. **Audit libcurl usage**: create a rule in your EDR or SIEM to flag processes that import libcurl functions on Windows, as this is atypical for most legitimate software.  

### Network monitoring  

* **Log all outbound HTTPS POST requests** and correlate them with known proxy settings.  
* **Inspect TLS traffic for anomalous client‑hello parameters** that may indicate custom cryptographic libraries.  
* **Set up a proxy that requires authentication**; the fallback logic of the stager will likely fail if it cannot automatically use the proxy.  

### Incident response preparation  

* **Maintain a baseline of services** on each host; any newly created service in the *netsvcs* group should trigger an alert.  
* **Regularly export the LSA registry key** and compare it against a known‑good snapshot.  

```cmd
reg export "HKLM\SYSTEM\CurrentControlSet\Control\Lsa" C:\temp\lsa_backup.reg
```

> **Warning:** Exporting the registry is read‑only and safe, but storing the file on an unsecured location could expose sensitive configuration data.  

* **Implement file‑integrity monitoring** for the directories *OpenAI*, *DnsCache*, and *LINE*; any DLL placed there should be investigated.  

### Patch and update  

While the backdoor does not exploit a specific vulnerability, keeping the operating system and all installed software up to date reduces the attack surface for the initial phishing delivery vector and any secondary payloads the group may drop.

## Key takeaways  

- Lazarus’s BLINDINGCAN has been rebuilt with modern cryptography (X25519, ChaCha20) and a new transport layer (libcurl), raising its stealth level.  
- The malware can persist via a privileged Windows service or by registering as an LSA security package, both of which grant high‑level system rights.  
- Adaptive C2 logic that falls back to system proxy settings makes network‑based blocking less effective.  
- Detection strategies should focus on unusual service creation, LSA registry modifications, unexpected libcurl imports, and the appearance of DLLs in non‑standard folders.  
- Strengthening email hygiene, endpoint monitoring, and outbound network visibility are the most practical defenses against this evolving threat.
