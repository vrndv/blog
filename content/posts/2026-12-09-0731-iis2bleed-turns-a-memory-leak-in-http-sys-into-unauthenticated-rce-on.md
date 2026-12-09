---
title: "IIS2Bleed turns a memory leak in HTTP.sys into unauthenticated RCE on IIS"
description: "A newly disclosed flaw in Windows’ HTTP.sys driver can expose ASP.NET keys and enable remote code execution on IIS servers if left unpatched."
date: 2026-12-09T07:31:06+00:00
category: "Cybersecurity"
tags: ["iis", "http.sys", "memory-leak", "rce", "patch-management"]
source_name: "The Hacker News"
source_url: "https://thehackernews.com/2026/12/iis2bleed-researchers-turn-75-rated.html"
image: "https://live.staticflickr.com/22/31436961_33399f4066_b.jpg"
image_alt: "Server room"
image_credit: "sylvar"
image_credit_url: "https://www.flickr.com/photos/44124401501@N01"
image_source_url: "https://www.flickr.com/photos/44124401501@N01/31436961"
image_license: "BY 2.0"
image_license_url: "https://creativecommons.org/licenses/by/2.0/"
draft: false
ai_assisted: true
model: "openai/gpt-oss-120b"
---
## What happened  

According to The Hacker News, researchers from HWG Sababa and Equixly identified a bug in **HTTP.sys**, the kernel‑mode driver that processes HTTP/2 and HTTP/3 traffic for IIS. The flaw appears when a client requests multiple byte ranges of a single file. If the driver cannot serve one of the requested ranges, it mistakenly retains the old range count and appends an extra segment that reads past the end of the file.  

Because the extra segment is drawn from the memory of the IIS worker process, any data held there – including the **web.config** file and the ASP.NET **machineKey** – can be leaked to the remote requester. In the researchers’ lab, they were able to retrieve a machineKey and, using it, execute commands as the application‑pool identity without authenticating.  

Microsoft released a fix for the issue (tracked as CVE‑2026‑145705) in its latest security updates, assigning it a 7.5‑out‑of‑10 severity rating for the information‑leak aspect. The researchers, however, rated the full attack chain at 9.8, calling it **critical** because it can lead to unauthenticated remote code execution (RCE) under default IIS configurations.  

Key conditions for the exploit to succeed are:

* HTTP/2 or HTTP/3 must be enabled.  
* The web.config file must have an 8.3 short name (a default on many installations).  
* The `runAllManagedModulesForAllRequests` setting must be disabled.  
* A machineKey must be present in the configuration (also default).  

If any of these defaults are altered, the attack surface shrinks, but the underlying memory‑leak remains a serious concern for any Windows service that relies on HTTP.sys for HTTP/2 or HTTP/3 handling.

## Why it matters  

### 1. Direct access to cryptographic secrets  
The **machineKey** is the cornerstone of ASP.NET’s view‑state protection, authentication cookies, and other encrypted data exchanged with browsers. Possession of this key lets an attacker forge valid authentication tokens, tamper with view‑state, and ultimately run arbitrary code in the context of the web application.  

### 2. Unauthenticated RCE on production servers  
Because the exploit requires no credentials, any remote host that can reach the vulnerable IIS server can trigger the chain. In the lab, the researchers achieved code execution in under a second across dozens of requests. For a live internet‑facing site, this translates to a rapid “one‑shot” compromise.  

### 3. Broad impact across Windows versions  
While the advisory lists specific patched builds, the underlying driver is shared across many Windows releases. Any service that uses HTTP.sys for HTTP/2/3 (not just IIS) could leak memory in the same way, expanding the potential attack surface beyond web servers.  

### 4. Potential for denial‑of‑service  
A single malformed request can also crash the server, giving an attacker a low‑effort way to cause service disruption even if they do not pursue the full RCE path.  

The SANS Internet Storm Center flagged the bug as “trivially exploitable” for extracting secrets such as web.config, reinforcing the urgency of applying the patch.

## What you can do  

### Patch immediately  
The most effective mitigation is to install the latest Windows updates that contain the fix for CVE‑2026‑145705. On Windows 11 24H2 (Enterprise/Education) and supported Windows Server releases, this patch is included in the recent Patch Tuesday roll‑out.  

```powershell
# Windows Update via PowerShell (run as Administrator)
Install-Module -Name PSWindowsUpdate -Force
Import-Module PSWindowsUpdate
Get-WindowsUpdate -AcceptAll -Install -AutoReboot
```

> **Warning:** The command will install all pending updates and may reboot the system. Ensure you have a maintenance window or have saved work before running.  

### Verify HTTP/2 and HTTP/3 settings  
If you cannot patch immediately, consider disabling HTTP/2 and HTTP/3 on IIS to block the vulnerable code path:

```powershell
# Disable HTTP/2 and HTTP/3 for a specific site (replace "Default Web Site")
Import-Module WebAdministration
Set-WebConfigurationProperty -Filter "system.webServer/httpProtocol" -PSPath "IIS:\Sites\Default Web Site" -Name "allowHttp2" -Value $false
Set-WebConfigurationProperty -Filter "system.webServer/httpProtocol" -PSPath "IIS:\Sites\Default Web Site" -Name "allowHttp3" -Value $false
```

> **Warning:** Disabling these protocols may affect performance for clients that support them. Test in a non‑production environment first.  

### Harden ASP.NET configuration  

* **Enable `runAllManagedModulesForAllRequests`** – this forces the managed pipeline to process every request, mitigating the specific range‑handling bug.  

```xml
<!-- In web.config -->
<system.webServer>
    <modules runAllManagedModulesForAllRequests="true" />
</system.webServer>
```

* **Remove 8.3 short names** for critical configuration files if they are not required.  

```cmd
# Disable 8.3 name creation on a volume (run as Administrator)
fsutil behavior set disable8dot3 1
```

> **Warning:** Changing the 8.3 setting affects the entire volume and may impact legacy applications.  

### Monitor for anomalous memory reads  

Enable HTTP.sys tracing to capture unusual range‑request patterns. Look for spikes in `HttpSys` event IDs that indicate out‑of‑bounds reads.  

```powershell
# Enable ETW tracing for HTTP.sys (requires Windows Performance Toolkit)
logman start HttpSysTrace -p Microsoft-Windows-HttpService -ets
```

Collect logs and review for requests that ask for many ranges or unusually large range sets.

### Conduct a secret‑scan  

Run a quick scan of your web roots for exposed **machineKey** values or other sensitive configuration files that may have been leaked before patching.

```bash
# Example using grep on a mounted share (Linux host)
grep -R "machineKey" /mnt/webroot/
```

If you locate a key in a public repository or backup, rotate it immediately and invalidate existing authentication cookies.

## Key takeaways  

* A memory‑leak bug in HTTP.sys can expose ASP.NET machineKey and other secrets, enabling unauthenticated RCE on IIS.  
* Microsoft rates the leak at 7.5/10, but the full exploit chain is critical (9.8/10) under default IIS settings.  
* Patch the latest Windows updates without delay; the fix is included in the most recent Patch Tuesday release.  
* As a stop‑gap, disable HTTP/2/3, enable `runAllManagedModulesForAllRequests`, and consider removing 8.3 short names.  
* Monitor HTTP.sys logs and scan for leaked keys to detect any pre‑patch exposure.  

Staying current with Windows updates and tightening IIS configuration are the most reliable defenses against IIS2Bleed and similar driver‑level vulnerabilities.
