---
title: "17 Years of KrebsOnSecurity: Lessons from Botnets, Proxy Abuse, and Supply‑Chain Hacks"
description: "A look back at KrebsOnSecurity’s 17th anniversary, covering the Kimwolf IoT botnet, residential proxy misuse, and recent supply‑chain attacks, plus practical steps to protect yourself."
date: 2026-12-30T03:17:13+00:00
category: "Cybersecurity"
tags: ["botnet", "residential-proxy", "supply-chain", "incident-response", "hardening"]
source_name: "krebsonsecurity.com"
source_url: "https://krebsonsecurity.com/2026/12/happy-17th-birthday-to-krebsonsecurity-com/"
draft: false
ai_assisted: true
model: "openai/gpt-oss-120b"
---
## What happened  

According to KrebsOnSecurity, the blog marked its 17th year amid a “turbulent” 2026 that tested many security assumptions.  

- **Kimwolf IoT botnet** – The botnet exploded across millions of Internet‑of‑Things devices at the end of 2025, fueling record‑breaking DDoS attacks throughout 2026. Researchers traced its rapid spread to a common weakness in “residential proxy” services that silently rented compromised IP addresses. By February, a 23‑year‑old Ottawa resident was identified as the likely operator, and he was arrested in May on charges in both Canada and the United States.  

- **Residential proxy services repurposed** – Once a favorite “last‑mile” tool for anonymizing traffic, many of these services rebranded as ultra‑cheap bandwidth providers for AI data‑scraping. Investigations found proxy nodes embedded in government and corporate networks—including the White House—alongside malicious mobile apps and numerous Android TV streaming boxes shipped with proxy malware pre‑installed.  

- **Popa IoT botnet takedown** – Two weeks after security firms linked the Popa botnet to a publicly‑traded Israeli firm, the FBI seized the associated proxy platform and control servers.  

- **Smart‑TV proxy abuse** – In July, it was revealed that over 40 % of apps in LG Electronics USA’s web store bundled software that turned smart TVs into residential proxy nodes. LG responded by suspending any such apps.  

- **TeamPCP supply‑chain campaign** – Late 2025 saw the emergence of the TeamPCP group, which injected malicious code into hundreds of open‑source tools and extorted victims. By mid‑2026, a 21‑year‑old Australian was identified as the group’s leader and arrested, along with another Australian suspect.  

- **CISA credential leak** – A contractor accidentally published roughly 844 MB of agency data, including admin keys for three AWS GovCloud accounts, to a public GitHub repository named “Private‑CISA.” The data remained exposed for nearly six months. When Congress questioned the delay in revoking the credentials, CISA blamed its complex internal architecture.  

Despite publishing fewer stories than in previous years, the blog attracted a record audience in 2026, underscoring continued public appetite for clear, investigative security reporting.  

## Why it matters  

### Botnets and IoT proliferation  
The Kimwolf and Popa incidents highlight how quickly insecure IoT devices can be conscripted into massive botnets. A single unpatched device can become a launch point for DDoS attacks that disrupt services worldwide.  

### Residential proxies as a double‑edged sword  
While residential proxies can provide legitimate privacy benefits, their abuse as “last‑mile” anonymizers and cheap AI‑scraping infrastructure creates a hidden attack surface. When these proxies are embedded in trusted networks or consumer devices, they become a conduit for malicious traffic, data exfiltration, and credential theft.  

### Supply‑chain risk amplification  
TeamPCP’s campaign demonstrates that compromising open‑source tools can cascade to countless downstream projects. Organizations that blindly trust third‑party libraries expose themselves to hidden backdoors and ransomware extortion.  

### Government data exposure  
The CISA incident is a stark reminder that even well‑funded agencies can suffer from simple operational mistakes—misplaced credentials on public code repositories can grant attackers privileged access to sensitive cloud environments.  

Collectively, these events illustrate a convergence of three trends: the explosion of insecure edge devices, the commoditization of proxy services for AI data collection, and the growing reliance on shared software ecosystems. Each trend expands the attack surface and raises the stakes for defenders across all sectors.  

## What you can do  

### Harden IoT and edge devices  

1. **Change default credentials** on every device you deploy.  
2. **Apply firmware updates** as soon as manufacturers release them.  
3. **Segment IoT** onto a separate VLAN or firewall zone, restricting outbound traffic to only what is required.  

```bash
# Example: Create an isolated VLAN on a Linux bridge (run as root)
ip link add name br-iot type bridge
ip link set dev br-iot up
ip link add name vlan100 link eth0 type vlan id 100
ip link set dev vlan100 up
brctl addif br-iot vlan100
```

> **Warning:** The above commands modify network interfaces; ensure they match your environment before executing.  

### Detect and block malicious residential proxies  

- **Monitor outbound traffic** for unusual patterns such as high‑volume HTTP/HTTPS requests to unknown IP ranges, especially from devices that normally generate little traffic (e.g., smart TVs).  
- **Use threat‑intel feeds** that list known residential proxy IPs and block them at the perimeter.  
- **Inspect DNS queries** for domains associated with proxy‑service registrars.  

```bash
# Simple iptables rule to drop traffic to a known proxy IP list
iptables -A OUTPUT -d <proxy-ip-1> -j DROP
iptables -A OUTPUT -d <proxy-ip-2> -j DROP
```

Replace `<proxy-ip‑x>` with actual addresses from a reputable blocklist.  

### Secure your software supply chain  

1. **Pin dependencies** to specific versions and verify checksums.  
2. **Run automated SBOM (Software Bill of Materials) generators** to track all third‑party components.  
3. **Enable reproducible builds** where possible, and audit any new upstream commits before integration.  

### Protect cloud credentials  

- **Treat any credential in source control as a breach**; rotate keys immediately if you suspect exposure.  
- **Enforce least‑privilege IAM policies** for cloud accounts, especially for GovCloud or other high‑value environments.  
- **Enable secret‑scanning tools** (e.g., GitGuardian, TruffleHog) in CI pipelines to catch accidental commits.  

```yaml
# Example GitHub Actions step to scan for secrets (safe, read‑only)
- name: Secret Scan
  uses: trufflesecurity/trufflehog@v3
  with:
    path: .
```

### General best practices  

- **Implement multi‑factor authentication (MFA)** on all privileged accounts.  
- **Maintain an incident‑response playbook** that includes steps for rapid credential revocation and network isolation.  
- **Educate users** about the risks of installing apps from unofficial stores, especially on smart‑TV platforms.  

## Key takeaways  

- **IoT insecurity fuels large‑scale botnets**; regular patching and network segmentation are essential.  
- **Residential proxy services are being weaponized** for AI data scraping and can infiltrate even high‑profile networks.  
- **Supply‑chain attacks remain a potent threat**; lock down dependencies and audit code before use.  
- **Human error in handling credentials can expose critical infrastructure**; adopt automated secret scanning and strict IAM controls.  

By applying layered defenses—device hardening, traffic monitoring, supply‑chain vigilance, and credential hygiene—organizations can reduce the likelihood of becoming unwitting participants in the kinds of attacks highlighted by KrebsOnSecurity’s 17‑year journey.
