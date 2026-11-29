---
title: "PocketBase development relocates off GitHub – what users need to know"
description: "PocketBase’s source code and release channel have moved to a personal site, ending the GitHub mirror. Learn how to stay updated and keep your deployments secure."
date: 2026-11-29T03:32:28+00:00
category: "Tech Explained"
tags: ["pocketbase", "open-source", "repository", "updates", "security"]
source_name: "github.com"
source_url: "https://github.com/pocketbase/pocketbase/issues/7872"
image: "https://live.staticflickr.com/4056/4453099608_e3876da9d4_b.jpg"
image_alt: "Server Room By Lamp Light"
image_credit: "Donovan Henneberg-Verity"
image_credit_url: "https://www.flickr.com/photos/46891752@N02"
image_source_url: "https://www.flickr.com/photos/46891752@N02/4453099608"
image_license: "BY-SA 2.0"
image_license_url: "https://creativecommons.org/licenses/by-sa/2.0/"
draft: false
ai_assisted: true
model: "openai/gpt-oss-120b"
---
## What happened  

According to the issue posted on the PocketBase GitHub page, the project’s repository has been moved to a new location at `https://ganigeorgiev.com/pocketbase/pocketbase`. All future development, releases, and security announcements will be published only on the site `https://ganigeorgiev.com/pocketbase`. The author explicitly states that there will be no maintained GitHub mirror. Users who previously “watched” the GitHub repo for new releases or security updates must now subscribe to the new location to continue receiving notifications.  

## Why it matters  

### 1. Loss of GitHub‑based notification mechanisms  
GitHub provides built‑in features such as watch/star alerts, release RSS feeds, and automatic security alerts for dependent projects. When a project disappears from GitHub, those conveniences disappear as well. If you relied on GitHub’s watch feature, you will no longer receive any signal that a new version or a critical security fix has been published.  

### 2. Potential for missed security patches  
PocketBase is a lightweight backend‑as‑a‑service used in many small‑to‑medium applications. Missing a security update could leave a deployed instance vulnerable to known issues that have been patched upstream. Because the new site does not automatically integrate with the GitHub security advisory ecosystem, you need to take manual steps to stay informed.  

### 3. Trust and supply‑chain considerations  
Any time a project changes its distribution channel, it’s a good moment to verify the authenticity of the new source. The new URL is a personal domain rather than a well‑known hosting platform, so you should confirm that the code you download is the same as the official PocketBase releases.  

### 4. Impact on automation pipelines  
CI/CD pipelines that pull the source directly from GitHub (e.g., `git clone https://github.com/pocketbase/pocketbase.git`) will break. Build scripts, Dockerfiles, and deployment manifests that reference the old URL must be updated, or they will fail at fetch time.  

## What you can do  

Below are concrete steps to transition smoothly and keep your PocketBase installations secure.  

### 1. Update your source references  

Replace any hard‑coded GitHub URLs with the new location. For a typical `git clone` command:  

```bash
# Old command (will no longer work)
git clone https://github.com/pocketbase/pocketbase.git

# New command
git clone https://ganigeorgiev.com/pocketbase/pocketbase.git
```

> **Warning**: Run the new clone in a fresh directory first to verify the contents before overwriting any production code.  

### 2. Resubscribe to release notifications  

The new site offers an RSS feed for releases (usually at `/releases.rss` or similar). Add the feed to your preferred RSS reader or feed aggregator. If the site provides an email newsletter, consider signing up.  

```bash
# Example: adding the RSS feed to a local feed reader (feedreader-cli)
feedreader add https://ganigeorgiev.com/pocketbase/releases.rss
```  

### 3. Verify release authenticity  

Because the project no longer uses GitHub’s signed release assets, look for any provided checksums or PGP signatures on the download page. After downloading a binary or source tarball, verify the checksum:  

```bash
# Assuming a SHA256 checksum file is published
curl -O https://ganigeorgiev.com/pocketbase/pocketbase-vX.Y.Z.tar.gz
curl -O https://ganigeorgiev.com/pocketbase/pocketbase-vX.Y.Z.sha256
sha256sum -c pocketbase-vX.Y.Z.sha256
```  

If a PGP signature is available, import the maintainer’s public key (if published) and verify:  

```bash
gpg --import maintainer-key.asc
gpg --verify pocketbase-vX.Y.Z.tar.gz.asc pocketbase-vX.Y.Z.tar.gz
```  

### 4. Adjust CI/CD pipelines  

Search your repositories for any references to the old GitHub URL and replace them. For example, in a GitHub Actions workflow:  

```yaml
# Old checkout step
- uses: actions/checkout@v3
  with:
    repository: pocketbase/pocketbase

# New checkout step using a direct URL
- name: Checkout PocketBase
  run: |
    git clone https://ganigeorgiev.com/pocketbase/pocketbase.git
```  

If you use Docker images that are built from the source, update the `Dockerfile` accordingly.  

### 5. Monitor for security advisories elsewhere  

Since GitHub’s security alerts won’t apply, consider adding PocketBase to a broader vulnerability monitoring service (e.g., OSS‑Index, Snyk, or a custom CVE feed). This gives you a second line of defense if a critical issue is disclosed.  

### 6. Archive the old repository (optional)  

If you need a historical snapshot of the GitHub repository for compliance or audit purposes, you can create a local mirror before the site disappears:  

```bash
git clone --mirror https://github.com/pocketbase/pocketbase.git
cd pocketbase.git
git bundle create ../pocketbase-archive.bundle --all
```  

Store the bundle in a safe location; it can be used later to reconstruct the repository if needed.  

## Key takeaways  

- PocketBase’s official codebase has moved from GitHub to a personal domain; the GitHub mirror is no longer maintained.  
- Users must update all Git URLs, subscribe to the new RSS or email feed, and verify the authenticity of downloads.  
- Automation pipelines and monitoring tools need to be re‑configured to point at the new location.  
- Because GitHub security alerts are gone, supplement your vigilance with external vulnerability trackers.  

Staying on top of the new distribution channel ensures you continue receiving important bug fixes and security patches, keeping your PocketBase‑backed applications safe and functional.
