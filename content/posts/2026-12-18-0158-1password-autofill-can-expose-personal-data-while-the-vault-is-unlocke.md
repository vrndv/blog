---
title: "1Password autofill can expose personal data while the vault is unlocked"
description: "A flaw in 1Password’s browser extension lets any visited page infer names, emails and partial card numbers from the autofill menu."
date: 2026-12-18T01:58:23+00:00
category: "Cybersecurity"
tags: ["1password", "autofill", "privacy", "browser-extension", "data-leak"]
source_name: "terra.security"
source_url: "https://www.terra.security/blog/1leak-1password-autofill-leak"
image: "https://live.staticflickr.com/5336/9578157181_1718351349.jpg"
image_alt: "Keepass Password Manager"
image_credit: "xmodulo"
image_credit_url: "https://www.flickr.com/photos/91795203@N02"
image_source_url: "https://www.flickr.com/photos/91795203@N02/9578157181"
image_license: "BY 2.0"
image_license_url: "https://creativecommons.org/licenses/by/2.0/"
draft: false
ai_assisted: true
model: "openai/gpt-oss-120b"
---
## What happened  

According to Terra Security, researchers discovered that the 1Password browser extension leaks sensitive information whenever the vault is unlocked. The extension’s inline autofill menu – the drop‑down that appears under a name, email or credit‑card field – reveals the length of the menu to the page. By measuring how tall the menu is after each keystroke, a malicious page can infer which entries match the typed characters.  

The attack works without any user interaction: a page creates its own hidden input field, focuses it to trigger the autofill menu, and then repeatedly writes guesses into the field. After each guess the page asks the browser which element lies at a certain screen coordinate; the answer tells the script whether the menu is still present. If the menu remains, the guess matches at least one stored entry, so the script adds another character and tries again. In a few seconds the script can reconstruct:

* the first and last four digits of every saved credit‑card number,  
* full email addresses, and  
* full names stored in the vault.  

The researchers measured that on a typical vault it took roughly fifteen seconds to recover the partial card numbers for three cards and under thirty seconds to also obtain an email address. The technique is a form of DOM‑based clickjacking that exploits the fact that 1Password continues to shrink the menu as it filters entries, thereby exposing its height.

1Password has already patched the leakage of card digits (version 8.12.48.25) and the leakage of names (version 8.12.50.20). However, the default setting that shows email addresses and usernames in autofill suggestions still allows the same side‑channel, so the issue persists unless the user disables that option.

## Why it matters  

### Privacy of personal identifiers  
Names, email addresses and even the outer digits of credit‑card numbers are often used as identifiers for phishing, credential stuffing, and social engineering. An attacker who can harvest these values from every site a user visits while the vault is unlocked gains a rich profile without ever prompting the user.

### Browser‑extension attack surface  
Password managers are trusted to isolate stored secrets from the web page. This research shows that even well‑reviewed extensions can unintentionally expose metadata through UI side‑channels. The problem is not a classic script‑injection bug; it is a subtle interaction between the extension’s UI and the browser’s layout engine.

### User‑experience trade‑off  
The “Show emails and usernames in autofill suggestions” toggle is enabled by default because it improves convenience. Users who value privacy may not realize that this convenience feature can be weaponized. The balance between usability and security is a recurring theme in password‑manager design.

## What you can do  

### 1. Update the extension immediately  

```bash
# In Chrome or Edge
# Open the extensions page (chrome://extensions) and click “Update”
# In Firefox, go to about:addons → Extensions → gear icon → “Check for updates”
```

Make sure you are running at least version 8.12.50.20 (or the latest release) to get the patches for card numbers and names.

### 2. Disable email/username suggestions  

1. Open the 1Password extension settings.  
2. Navigate to **Settings → Autofill & Save → Suggestions**.  
3. Turn off **Show emails and usernames in autofill suggestions**.  

Disabling this option stops the menu from containing email addresses, eliminating the remaining side‑channel.

### 3. Lock your vault when not actively using it  

Most browsers allow you to set a short inactivity timeout for the 1Password vault. Enabling auto‑lock reduces the window during which any visited page could perform the brute‑force probe.

### 4. Use a dedicated browser profile for sensitive sessions  

If you need to browse sites that you do not fully trust, consider using a separate browser profile or a dedicated “work‑only” browser where the 1Password extension is disabled. This isolates the risk.

### 5. Verify your own exposure  

Terra Security provides a demo page that shows what data would leak from an unlocked vault. After updating and adjusting settings, you can open that page (or any similar test page) to confirm that no personal data is being exposed.

> **Caution:** The demo page only reads the height of the autofill menu; it does not retrieve the actual values. Running it is safe, but avoid any page that asks you to type real passwords or credit‑card numbers.

### 6. Stay informed  

Follow the 1Password security advisories and the Terra Security research blog for future updates. Password‑manager vendors occasionally release hotfixes for subtle UI bugs that are not captured by traditional CVE tracking.

## Key takeaways  

* A hidden UI element (the autofill drop‑down) can leak the size of the menu, which can be turned into a brute‑force side‑channel.  
* On unlocked vaults, this allows any visited page to infer names, email addresses, and the outer digits of saved cards.  
* The issue has been partially patched; card numbers and names are now safe, but email addresses still leak if the default “show emails” setting is left on.  
* Updating the extension and disabling the email suggestion toggle are the quickest mitigations.  
* Regularly locking the vault and using separate browser contexts further limit exposure.  

By understanding how UI side‑channels work and applying the simple hardening steps above, you can keep your password manager a trusted gatekeeper rather than an inadvertent data source.
