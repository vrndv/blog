---
title: "EU fines TikTok $2 billion for addictive design under the Digital Services Act"
description: "The European Commission has levied a record €2 billion penalty on TikTok, ordering the platform to disable infinite scroll, enforce screen‑time breaks and block nighttime use for minors."
date: 2026-12-17T20:58:40+00:00
category: "Cybersecurity"
tags: ["eu", "dsa", "tik-tok", "privacy", "minors"]
source_name: "Ars Technica"
source_url: "https://arstechnica.com/tech-policy/2026/12/tiktok-fined-2-billion-largest-yet-under-strict-eu-tech-law/"
image: "https://live.staticflickr.com/5208/5265644920_59361c4fa2_b.jpg"
image_alt: "For reasons i don't understand. Darth Vader is being used to sell smartphones on Japan."
image_credit: "jenny8lee"
image_credit_url: "https://www.flickr.com/photos/40146071@N00"
image_source_url: "https://www.flickr.com/photos/40146071@N00/5265644920"
image_license: "BY 2.0"
image_license_url: "https://creativecommons.org/licenses/by/2.0/"
draft: false
ai_assisted: true
model: "openai/gpt-oss-120b"
---
## What happened  

According to an Ars Technica report, the European Commission invoked the Digital Services Act (DSA) to impose a €2 billion fine on the short‑video platform TikTok. The regulator concluded that TikTok had failed to assess and mitigate the harmful effects of design elements such as infinite scroll, autoplay and the algorithmic “for you” feed.  

The Commission’s press release highlighted that the platform’s 189 million EU users—including a large proportion of minors—can easily watch more than 500 videos per day. Data cited by the EU showed that 15 percent of minors spend over four hours daily on the service, and that nearly a third of users aged 13‑17 exceed their intended usage, often logging in at night and disrupting sleep.  

In response, the Commission ordered TikTok to:  

* Disable infinite scroll and other “key addictive features.”  
* Implement effective screen‑time breaks.  
* Block minors from scrolling the feed during nighttime hours.  

TikTok announced plans to appeal the decision, describing the ruling as politically motivated and disputing the Commission’s risk‑assessment methodology.  

## Why it matters  

### Enforcement of the DSA  

The DSA is the EU’s first comprehensive framework that holds online platforms accountable for systemic risks such as mental‑health harms, disinformation and child safety. By levying the largest fine to date, the Commission signals that compliance will be enforced with substantial financial consequences.  

### Platform design as a risk vector  

The case underscores a growing regulatory focus on “attention‑engineering” techniques—features deliberately crafted to maximize user engagement. When such designs lead to compulsive use, especially among children, regulators are treating the resulting harm as a measurable risk that must be mitigated.  

### Precedent for other services  

While the ruling targets TikTok, the underlying logic applies to any service that employs endless feeds, autoplay or algorithmic recommendation loops. Companies operating in the EU will need to demonstrate concrete risk‑assessment processes and tangible mitigation measures, or face similar penalties.  

## What you can do  

Even if you are not a TikTok user, the broader lesson is to take control of your own digital habits and to help protect younger family members. Below are practical steps you can apply on most Linux‑based or Android devices.  

### 1. Audit app settings for “addictive” features  

Most platforms let you disable autoplay or limit continuous scrolling.  

```bash
# Example: Disable autoplay in a Chromium‑based browser
gsettings set org.gnome.desktop.interface enable-animations false
```  

> **Warning:** The command above only changes UI animation settings; it does not affect video playback. Use the platform’s built‑in settings to turn off autoplay.  

### 2. Enforce screen‑time limits  

Linux users can rely on the built‑in `systemd` timers or third‑party tools like `pam_limits`.  

```bash
# Install a simple timer utility
sudo apt-get install timekpr-next

# Launch the GUI to set daily limits per user
timekpr-next &
```  

On Android, the “Digital Wellbeing” suite provides daily usage caps and bedtime modes.  

### 3. Use DNS‑level content filters for minors  

Blocking access to specific domains during night hours can reduce impulsive scrolling.  

```bash
# Install Pi-hole (runs on a Raspberry Pi or any Linux box)
curl -sSL https://install.pi-hole.net | bash

# Add a schedule to block tik-tok.com from 22:00 to 07:00
pihole -b tik-tok.com
# Then edit /etc/crontab to enable/disable the block at the desired times
```  

> **Caution:** Modifying `/etc/crontab` requires root privileges. Double‑check syntax to avoid locking out legitimate traffic.  

### 4. Educate and model healthy habits  

Talk to younger users about the impact of endless feeds on sleep and mental health. Encourage “phone‑free” zones (e.g., dinner table) and set a shared family schedule for device‑free time.  

### 5. Stay informed about platform policy changes  

Regulatory actions often trigger updates to terms of service and privacy policies. Subscribe to official EU tech‑law newsletters or follow reputable tech‑policy blogs to know when a platform rolls out new safety features.  

## Key takeaways  

* The EU’s €2 billion fine marks the strongest enforcement of the Digital Services Act to date, targeting TikTok’s infinite scroll, autoplay and personalized feeds.  
* Regulators are treating design‑induced compulsive use—especially among minors—as a systemic risk that must be assessed and mitigated.  
* Companies must move beyond superficial screen‑time tools and implement structural changes, such as disabling endless‑scroll mechanisms and enforcing nighttime usage blocks.  
* Users can protect themselves by disabling autoplay, setting daily usage limits, employing DNS‑level night‑time blocks, and fostering open conversations about digital wellbeing.  

By understanding the regulatory landscape and taking proactive steps, individuals and families can reduce exposure to addictive design patterns while platforms work to meet their legal obligations.
