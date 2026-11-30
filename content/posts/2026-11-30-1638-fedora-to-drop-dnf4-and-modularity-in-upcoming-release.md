---
title: "Fedora to Drop DNF4 and Modularity in Upcoming Release"
description: "Fedora plans to remove the legacy DNF4 package manager and its modularity framework, completing the transition to DNF5."
date: 2026-11-30T16:38:43+00:00
category: "Tech Explained"
tags: ["fedora", "dnf", "package-management", "linux", "open-source"]
source_name: "LWN.net"
source_url: "https://lwn.net/Articles/1108358/"
image: "https://live.staticflickr.com/3519/3462607995_150a6b2624_b.jpg"
image_alt: "Server room"
image_credit: "torkildr"
image_credit_url: "https://www.flickr.com/photos/8718930@N07"
image_source_url: "https://www.flickr.com/photos/8718930@N07/3462607995"
image_license: "BY-SA 2.0"
image_license_url: "https://creativecommons.org/licenses/by-sa/2.0/"
draft: false
ai_assisted: true
model: "openai/gpt-oss-120b"
---
## What happened  

According to LWN.net, the Fedora Project introduced **DNF5**, a complete rewrite of the DNF package manager in C++, with the Fedora 41 release. While DNF5 is now the default, parts of the older **DNF4** stack and the associated **modularity** infrastructure remain embedded in the distribution and in the tooling used to build Fedora. After internal discussion, the Fedora Engineering Steering Committee (FESCo) approved a change proposal that will finally excise the legacy DNF4 components and retire the modularity feature that allowed multiple component streams with independent lifecycles. The removal is slated for a future Fedora release, following the necessary porting and testing work.

## Why it matters  

### Cleaner code base and faster development  

DNF5’s modern C++ codebase offers better performance, easier maintenance, and a more predictable dependency resolution algorithm compared to the Python‑heavy DNF4. Keeping both stacks alive forces developers to maintain duplicate code paths, test against two implementations, and carry legacy bugs. Eliminating DNF4 lets the Fedora community focus all effort on a single, actively‑developed package manager.

### End of modularity  

The modularity framework was introduced to let downstream users assemble custom “streams” of packages that could evolve on a different schedule from the main repository. Over time, the feature saw limited adoption and added complexity to the repository metadata and tooling. Its removal simplifies the repository format, reduces the surface area for bugs, and aligns Fedora with other major distributions that rely on a flat package set.

### Security and stability benefits  

Fewer code paths mean fewer opportunities for regressions. A single, well‑audited package manager reduces the attack surface for supply‑chain attacks that could exploit obscure bugs in legacy code. Moreover, the modern C++ implementation benefits from stronger type safety and memory‑management guarantees, which can translate into fewer crashes during system updates.

### Impact on downstream projects  

Any third‑party tools, scripts, or CI pipelines that still invoke DNF4 commands directly (e.g., `dnf5` vs. `dnf`) will need to be audited. Build systems that reference modularity metadata will also require adjustments. The change proposal acknowledges this and calls for a transition period during which both stacks coexist, but the eventual goal is a clean break.

## What you can do  

### 1. Audit your scripts and automation  

Search for explicit calls to the old binary (`dnf`) that might resolve to DNF4 in older Fedora releases. Replace them with the generic `dnf` command, which now points to DNF5, or use `dnf5` explicitly if you want to be future‑proof.

```bash
# Example: find legacy DNF calls in a project
grep -R \"dnf \" ~/my‑project/scripts
```

### 2. Test updates on a non‑production system  

Before the removal lands, spin up a Fedora virtual machine (or container) with the current release and run a full system upgrade. Verify that all packages resolve correctly and that no modularity streams are required.

```bash
# Using podman to create a temporary Fedora container
podman run -it --rm fedora:latest bash
dnf upgrade -y
```

> **Warning:** Running `dnf upgrade -y` will modify the container’s package set, but the container is discarded after exit, so no permanent changes occur on your host.

### 3. Review third‑party repositories  

If you add external repos (e.g., COPR, RPM Fusion), check their documentation for any references to modularity. Most have already migrated, but a quick glance can prevent surprises when the metadata format changes.

### 4. Follow the Fedora mailing lists  

The Fedora engineering mailing list and the FESCo announcements will provide timelines and migration guides. Subscribing ensures you receive early notice of any deprecation warnings or required configuration changes.

### 5. Contribute to the transition  

If you maintain tooling that interacts with DNF (e.g., CI pipelines, custom installers), consider submitting patches upstream to handle the DNF5‑only path. Fedora welcomes contributions that ease the migration for the broader ecosystem.

## Key takeaways  

- **DNF5** is now the default package manager in Fedora, offering performance and maintainability gains.  
- The **legacy DNF4** stack and the **modularity** framework will be removed in an upcoming release, after a transition period approved by FESCo.  
- This cleanup reduces maintenance overhead, improves security, and aligns Fedora with a simpler repository model.  
- Users and developers should audit scripts, test updates in isolated environments, and keep an eye on Fedora communications to ensure a smooth migration.  

By preparing now, you can avoid disruption when Fedora finally retires DNF4 and modularity, and you’ll benefit from a leaner, more reliable package management experience.
