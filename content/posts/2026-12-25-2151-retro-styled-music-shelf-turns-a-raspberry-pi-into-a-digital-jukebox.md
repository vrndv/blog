---
title: "Retro‑Styled Music Shelf Turns a Raspberry Pi Into a Digital Jukebox"
description: "A Raspberry Pi‑based front‑end shows your streaming albums as virtual CDs, bringing tactile nostalgia to modern music services."
date: 2026-12-25T21:51:15+00:00
category: "Tech Explained"
tags: ["music", "raspberry-pi", "home-automation", "python", "javascript"]
source_name: "Hackaday"
source_url: "https://hackaday.com/2026/12/25/mass-ively-skeumorphic-interface-makes-digital-music-fun-again/"
draft: false
ai_assisted: true
model: "openai/gpt-oss-120b"
---
## What happened  

According to Hackaday, hobbyist **MrEcosse** released the *MASS Music Assistant Shelf Selector*, a skeuomorphic front‑end for the open‑source **Music Assistant** server. The project runs on a Raspberry Pi 5 attached to a large touchscreen and presents your digital collection as a row of CD cases on a virtual shelf. Selecting a case starts playback through Music Assistant, which can pull tracks from local files, Spotify, internet radio, podcasts, audiobooks, or any source Music Assistant supports.  

The interface includes several visual modes:  

* **Albums** – displayed as CD jackets on a shelf.  
* **Playlists** – rendered as mixtape covers.  
* **Internet radio** – shown as an old‑style tabletop radio.  
* **Party mode** – expands to a full‑width jukebox view for guests.  

All of the UI is built with JavaScript and Python, so it can run on any system that can host Music Assistant, though the author packaged it for a Pi 5 with a wide touchscreen. The code is publicly available on GitHub for anyone to clone, modify, or extend.  

## Why it matters  

### Bridging nostalgia and modern streaming  

Physical media nostalgia has surged, yet many users have already digitized their libraries. Traditional media players on smartphones or web browsers lack the tactile feel of handling a CD case or mixtape. By mimicking those analog cues, the Shelf Selector offers a more engaging way to browse large collections, especially for households that enjoy a “retro” aesthetic.  

### Open‑source home‑automation integration  

Music Assistant is a community‑driven media server that can aggregate multiple streaming services and local libraries. The Shelf Selector adds a dedicated UI layer without locking users into a proprietary ecosystem. Because it communicates with Music Assistant over its API, it can coexist with other Home Assistant automations, such as voice‑controlled speakers or lighting scenes that react to playback.  

### Low‑cost, extensible hardware  

A single Raspberry Pi 5 plus a touchscreen can replace a dedicated jukebox, smart speaker display, or tablet dock. For makers, the project demonstrates how a modest SBC can serve as a multi‑purpose smart‑home hub, handling music selection while leaving the heavy lifting (audio decoding, streaming) to the Music Assistant backend.  

### Community‑driven development  

Publishing the source on GitHub invites contributions, forks, and custom skins. Hobbyists can add new modes (e.g., vinyl record stacks, cassette decks) or integrate additional services like YouTube Music. The open nature also encourages security‑focused audits of the code that talks to external APIs.  

## What you can do  

### 1. Set up Music Assistant  

If you don’t already run Music Assistant, start with its official installation guide. It runs on Docker, a virtual environment, or directly on a Linux host.  

```bash
# Example: Docker installation (safe, non‑destructive)
docker run -d \
  --name music-assistant \
  -p 8095:8095 \
  -v /path/to/config:/config \
  ghcr.io/music-assistant/server:latest
```  

Replace `/path/to/config` with a directory you own. The container will expose the web UI on port 8095.  

### 2. Deploy the Shelf Selector  

Clone the repository and install its Python requirements.  

```bash
git clone https://github.com/MrEcosse/mass-shelf-selector.git
cd mass-shelf-selector
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```  

### 3. Connect to Music Assistant  

Edit the configuration file (usually `config.yaml` or similar) to point at your Music Assistant instance:  

```yaml
music_assistant:
  host: http://<your-pi-ip>:8095
  api_key: YOUR_API_KEY   # obtain from Music Assistant UI
```  

### 4. Attach a touchscreen  

Any HDMI‑compatible touchscreen will work. For a Pi 5, connect via the HDMI port and USB for touch input. Calibrate if needed using `xinput` or the Raspberry Pi OS display settings.  

### 5. Launch the UI  

Run the front‑end with the provided start script.  

```bash
python run_ui.py
```  

The UI will open in full‑screen mode, showing the virtual CD shelf.  

### 6. Harden the setup  

* **Network isolation** – place the Pi on a separate VLAN or firewall zone if it only needs to talk to your home‑network media devices.  
* **API key protection** – store the Music Assistant API key in a file with permissions `600` and reference it via an environment variable.  
* **Automatic updates** – enable unattended upgrades for the OS and schedule a weekly `git pull` to keep the UI code current.  

### 7. Extend or customize  

Because the UI is JavaScript‑driven, you can edit the HTML/CSS to change the visual theme, or add new “mode” screens by extending the Python backend. Contributions are welcomed on the GitHub repo.  

## Key takeaways  

* The MASS Music Assistant Shelf Selector turns a Raspberry Pi 5 + touchscreen into a retro‑styled music browser that works with any source Music Assistant can handle.  
* Its skeuomorphic design satisfies the current wave of physical‑media nostalgia while keeping the convenience of streaming services.  
* Being open‑source and API‑driven, it integrates cleanly with broader Home Assistant automations and can be hardened for home‑network use.  
* Setting it up is straightforward: install Music Assistant, clone the UI repo, configure the API connection, and run the Python launcher.  
* Makers can use the project as a base for further experimentation—adding new visual metaphors, supporting additional services, or tightening security.  

Enjoy browsing your digital library the way you used to flip through CD cases, without ever needing to dust a physical shelf again.
