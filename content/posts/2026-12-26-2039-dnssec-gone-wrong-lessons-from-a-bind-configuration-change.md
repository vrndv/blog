---
title: "DNSSEC Gone Wrong: Lessons from a BIND Configuration Change"
description: "A sysadmin’s experience with BIND’s DNSSEC policy shift shows why careful migration and documentation matter."
date: 2026-12-26T20:39:45+00:00
category: "Cybersecurity"
tags: ["dnssec", "bind", "sysadmin", "configuration", "documentation"]
source_name: "Lobsters"
source_url: "https://www.ralfj.de/blog/2026/12/22/dnssec.html"
image: "https://live.staticflickr.com/5319/14199267466_15af05d2be_b.jpg"
image_alt: "IMG_6527"
image_credit: "Silicon Prairie News"
image_credit_url: "https://www.flickr.com/photos/38190880@N06"
image_source_url: "https://www.flickr.com/photos/38190880@N06/14199267466"
image_license: "BY 2.0"
image_license_url: "https://creativecommons.org/licenses/by/2.0/"
draft: false
ai_assisted: true
model: "openai/gpt-oss-120b"
---
## What happened  

According to the author’s blog post, a long‑time BIND user had been signing the **ralfj.de** zone with DNSSEC for over ten years using the `auto-dnssec maintain;` option. This setting let the server generate keys once, keep them static, and let the zone file stay unsigned while BIND performed the signing automatically.  

A recent distribution upgrade removed the `auto-dnssec` directive from BIND. The upstream documentation now recommends switching to the newer `dnssec-policy` syntax, with an example that simply replaces the old line with  

```bind
dnssec-policy default;
```  

The default policy automatically creates fresh key pairs for the zone. Because the author’s registrar had been configured with the original keys, the new keys were unknown to the parent zone. As a result, DNSSEC validation began to fail for the domain.  

With no clear migration guide, the sysadmin spent minutes trying to revert to the old behavior, only to discover that the process is “complicated.” The temporary fix was to ask the registrar to disable DNSSEC for the domain, accepting a period of potential resolution failures until the parent zone cleared the broken chain.  

The core issue was a lack of warning about the policy’s key‑rotation behavior and no guidance on how to keep the existing keys in sync with the parent zone after the change.

## Why it matters  

### DNSSEC reliability depends on coordination  

DNSSEC adds cryptographic signatures to DNS data, allowing resolvers to verify that responses haven’t been tampered with. The trust chain extends from the root zone down to each delegated zone. If a child zone’s signing keys differ from those registered with the parent, validation fails and legitimate queries can be dropped.  

For small operators or hobbyists, the DNSSEC workflow often consists of:

1. Generating a key pair on the authoritative server.  
2. Publishing the public key (DS record) with the registrar.  
3. Letting the server sign responses automatically.  

When a software upgrade silently changes how keys are managed, the delicate coordination in step 2 is broken, leading to downtime that can affect email, web traffic, and any service relying on DNS.

### Documentation gaps increase operational risk  

The BIND developers’ decision to deprecate `auto-dnssec` was technically sound—modern policies provide more flexibility and automation. However, the migration path was under‑documented. Sysadmins who set up their zones years ago may no longer recall the exact steps needed to preserve existing keys. Without explicit warnings, the default behavior can unintentionally invalidate a domain.

### Small deployments lack automation pipelines  

Large providers often have automated processes that push new keys to the parent zone via API calls. The default policy assumes such a pipeline exists. For a single‑server setup, that assumption is false, making the default unsuitable without manual intervention.

## What you can do  

### 1. Audit your DNSSEC configuration before upgrades  

Before applying any major package upgrade that touches BIND or other DNS software, check the changelog for deprecations. Look specifically for changes to `auto-dnssec`, `inline-signing`, or `dnssec-policy`.  

```bash
# Example: view the BIND changelog (adjust path for your distro)
grep -i dnssec /usr/share/doc/bind/changelog.Debian.gz | zcat
```

### 2. Preserve existing keys manually  

If you must move to `dnssec-policy`, recreate the old behavior by defining a static policy that references your current key files.  

```bind
dnssec-policy static {
    keys {
        ksk key-directory "Kexample.+007+12345.key";
        zsk key-directory "Kexample.+007+67890.key";
    };
    inline-signing yes;
};
zone "example.com" {
    type master;
    file "example.com.zone";
    dnssec-policy static;
};
```

Replace the placeholder file names with the actual key filenames you have on disk. This tells BIND to use the existing keys rather than generating new ones.

### 3. Verify the DS record matches your keys  

After adjusting the policy, compute the DS record from the current KSK and compare it with what the registrar has stored.

```bash
# Generate DS (SHA‑256) from the KSK
dnssec-dsfromkey -2 -f Kexample.+007+12345.key
```

If the output differs from the registrar’s DS, update the DS record through the registrar’s control panel. Most registrars provide a “DS record” field where you paste the output.

### 4. Test validation before going live  

Use public DNSSEC validation tools or the `dig` command with the `+dnssec` flag to ensure the chain validates.

```bash
dig +dnssec +multi example.com @8.8.8.8
```

Look for the `ad` (authenticated data) flag in the answer section. If it’s missing, validation failed.

### 5. Keep a migration checklist  

Create a simple checklist for future upgrades:

- [ ] Identify deprecated BIND options.  
- [ ] Export current key files (`*.key`, `*.private`).  
- [ ] Define a static `dnssec-policy` referencing those files.  
- [ ] Verify DS record with registrar.  
- [ ] Test with `dig +dnssec`.  
- [ ] Monitor logs for validation errors after reload.

Store this checklist in version control alongside your zone files so new team members can follow it.

### 6. Advocate for better documentation  

If you encounter undocumented migration steps, consider filing a bug or enhancement request with the BIND project. Community feedback often drives better release notes and migration guides.

## Key takeaways  

- **Defaults matter:** BIND’s new `dnssec-policy default` automatically rotates keys, which can break DNSSEC if the parent zone isn’t updated.  
- **Know your keys:** Always keep a copy of the KSK/ZSK files and the corresponding DS records.  
- **Test before you trust:** Use `dig +dnssec` or online validators to confirm the chain works after any change.  
- **Document your process:** A short, version‑controlled migration checklist saves time and prevents outages.  
- **Speak up:** Reporting missing migration guidance helps improve the ecosystem for everyone.
