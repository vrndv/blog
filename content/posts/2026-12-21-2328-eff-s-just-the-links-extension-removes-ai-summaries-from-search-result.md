---
title: "EFF’s “Just the Links” extension removes AI summaries from search results"
description: "A new free, open‑source browser add‑on from the EFF strips AI overviews from Google and Bing, restoring plain link lists for users and institutions."
date: 2026-12-21T23:28:40+00:00
category: "Cybersecurity"
tags: ["eff", "browser-extension", "privacy", "search", "open-source"]
source_name: "Ars Technica"
source_url: "https://arstechnica.com/gadgets/2026/12/effs-new-browser-extension-strips-google-and-bing-down-to-just-the-links/"
image: "https://live.staticflickr.com/3722/11276965026_bb5248cf36.jpg"
image_alt: "Flickr Black Day"
image_credit: "robjdickinson"
image_credit_url: "https://www.flickr.com/photos/45056616@N00"
image_source_url: "https://www.flickr.com/photos/45056616@N00/11276965026"
image_license: "BY 2.0"
image_license_url: "https://creativecommons.org/licenses/by/2.0/"
draft: false
ai_assisted: true
model: "openai/gpt-oss-120b"
---
## What happened  

The Electronic Frontier Foundation released a browser extension called **Just the Links** on December 14. The add‑on is designed to hide the AI‑generated answer boxes that now appear at the top of Google and Bing result pages. When the extension is active, those “AI Overviews” are filtered out, leaving only the traditional list of organic links.  

Just the Links is free, open source, and hosted on the EFF’s GitHub repository. It works by appending special query parameters to the search URL—`&noAI=1` for Bing and `&tbs=1` for Google—both of which are recognized by the respective search engines as a request to suppress AI summaries. The extension supports most major browsers on desktop (Firefox, Chrome, Safari, Vivaldi, Brave, Edge) and also runs on Firefox for Android and Safari for iOS.  

The EFF emphasizes that the extension does **not** collect any browsing data; all filtering happens locally on the user’s device. Early feedback shows strong adoption among privacy‑conscious users, schools, and libraries that want to avoid AI‑driven content in search results.

## Why it matters  

### 1. Restoring user choice  

AI answer boxes can obscure the full set of results, nudging users toward the first snippet rather than letting them explore the broader web. By removing these overlays, Just the Links gives people back the ability to scan all relevant links before clicking.

### 2. Reducing algorithmic bias exposure  

Machine‑generated summaries are produced by proprietary models whose training data and ranking logic are not transparent. Stripping them out reduces the risk of inadvertently surfacing biased or inaccurate information presented as an “answer.”

### 3. Supporting institutions with strict privacy policies  

Schools and libraries often have policies that limit data collection from minors. Because the extension does not transmit any data and runs entirely client‑side, it aligns with those requirements while still providing a functional search experience.

### 4. Demonstrating a practical, open‑source countermeasure  

The tool shows that community‑driven solutions can mitigate unwanted features of large platforms without needing to wait for the platforms themselves to change. It also highlights how simple URL parameters can be leveraged for user‑controlled customization.

## What you can do  

### Install the extension  

1. Visit the EFF’s GitHub releases page (search “EFF Just the Links GitHub”).  
2. Download the version for your browser (Chrome, Firefox, Safari, etc.).  
3. Follow the browser’s standard extension‑install flow.  

*Tip:* Verify the extension’s signature or checksum if you’re extra cautious about supply‑chain security.

### Verify it’s active  

- In Firefox, open `about:config`, locate `browser.urlbar.showSearchTerms.enabled`, and set it to `false`. This hides the full search URL in the address bar, making it easier to see the added parameters.  
- Perform a search on Google or Bing. Inspect the URL in the address bar; you should see `&tbs=1` (Google) or `&noAI=1` (Bing) appended.  

### Deploy on managed devices  

For schools or libraries using centralized device management:  

```bash
# Example for Windows devices managed via PowerShell
# WARNING: Run only on test machines first
$extensionUrl = "https://github.com/EFF/just-the-links/releases/latest/download/just-the-links-firefox.xpi"
$dest = "$env:APPDATA\Mozilla\Firefox\Profiles\*.default\extensions\just-the-links@eff.org.xpi"
Invoke-WebRequest -Uri $extensionUrl -OutFile $dest
```

*Warning:* The script above writes directly to a user profile. Test on a single machine before mass rollout.

### Combine with other privacy tools  

Just the Links works well alongside ad blockers, tracker blockers, and DNS‑level privacy solutions. Because it does not interfere with network traffic, you can keep existing privacy stacks intact.

### Provide feedback  

The project’s GitHub page includes an issue tracker. If you notice a search engine changing its parameters or a bug on a particular browser, open a ticket to help keep the extension functional.

## Key takeaways  

- **Just the Links** removes AI answer boxes from Google and Bing by adding simple URL flags, restoring a classic list‑of‑links view.  
- The extension is **free, open source, and privacy‑first**—all processing occurs locally with no data sent back to the EFF or any third party.  
- It supports **all major browsers** on desktop and mobile, making it a versatile tool for personal and institutional use.  
- Deploying the add‑on can help users avoid algorithmic bias, protect minors, and regain control over what search results they see.  
- Because it relies on public query parameters, staying up‑to‑date may require occasional maintenance; community contributions are encouraged.
