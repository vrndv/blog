---
title: "Spritely Goblins adds end‑to‑end encrypted, federated relays"
description: "Spritely Goblins 0.19.0 introduces Noise‑based E2EE relays that are stateless, cheap to run, and able to interoperate across servers."
date: 2026-12-22T21:49:43+00:00
category: "Tech Explained"
tags: ["encryption", "relay", "federated", "noise-protocol", "cli"]
source_name: "Lobsters"
source_url: "https://spritely.institute/news/spritely-goblins-v0-19-0-end-to-end-encrypted-relays.html"
image: "https://live.staticflickr.com/3636/3354592412_b436858c55_b.jpg"
image_alt: "Server rack"
image_credit: "towo™"
image_credit_url: "https://www.flickr.com/photos/24567257@N05"
image_source_url: "https://www.flickr.com/photos/24567257@N05/3354592412"
image_license: "BY-SA 2.0"
image_license_url: "https://creativecommons.org/licenses/by-sa/2.0/"
draft: false
ai_assisted: true
model: "openai/gpt-oss-120b"
---
## What happened

According to the Spritely Goblins announcement, version 0.19.0 ships the first usable implementation of a federated, end‑to‑end encrypted (E2EE) relay network for the OCapN protocol. The earlier “prelay” design encrypted traffic only while it was in transit; the relay itself could still read or alter messages. With a grant from NLnet, the new relay layer now uses the Noise Protocol framework to provide true E2EE, preventing intermediate relay instances from accessing payload data.

The release also adds a command‑line interface (the **goblins** CLI) with a `relay` subcommand that can start a relay instance using WebSocket for client‑to‑server traffic and Tor onion services for server‑to‑server traffic. Upon launch the tool prints two OCapN sturdyref URIs: one for administrative actions (account registration/removal) and one public URI for open registration.

Other notable points:

* Relays are **federated** and **stateless** – they do not store user data, making migration between relay operators trivial.
* The implementation is lightweight enough to run on inexpensive VPS boxes or on a home machine with a static IP (or via Tor).
* Only the WebSocket and Tor netlayers are currently supported; additional layers are planned.
* The OCapN specification has been updated, introducing breaking changes that require client updates. The Racket version of Goblins has not yet been updated, so Guile and Racket implementations cannot interoperate at this time.

## Why it matters

### End‑to‑end encryption in relays

Relays are often used to traverse NATs and firewalls, but if they can read traffic they become a privacy liability. By moving the encryption boundary to the endpoints and using a well‑studied protocol like Noise, Spritely Goblins removes that liability. This aligns the relay model with the security guarantees users expect from modern messaging apps and email.

### Federation without data hoarding

Most federated services (e.g., ActivityPub, email) store copies of messages on the server. Spritely’s stateless design keeps data on the client device, reducing the attack surface for server‑side breaches and simplifying compliance with data‑minimization regulations.

### Low resource requirements

Because the relay does not maintain persistent state, it consumes minimal RAM and CPU. This opens the door for community‑run relays on cheap cloud instances or even on Raspberry Pi‑class hardware, encouraging a more decentralized network topology.

### Compatibility challenges

The breaking changes in the OCapN draft mean that existing clients must be updated. The temporary lack of Racket support may fragment the user base, but the project’s roadmap indicates a quick catch‑up. Early adopters should be aware of these interoperability gaps.

## What you can do

### Run your own relay

If you have a VPS or a home server with a static IP, you can spin up a relay for testing or personal use. Below is a safe, non‑destructive command sequence that assumes you have the Goblins source installed and the `goblins` binary on your PATH.

```bash
# Create a directory for the relay’s state (adjust the path as needed)
mkdir -p ~/my-relay-instance

# Launch the relay using WebSocket for client connections and Tor for server‑to‑server links
goblins relay \
  --netlayer websocket \
  --netlayer tor \
  --state-dir ~/my-relay-instance
```

> **Warning:** The command starts a network service that listens on ports. Make sure the chosen ports are allowed by your firewall and that you understand the exposure of any public interfaces.

When the relay starts, it will output two sturdyref URIs. Keep the administrative URI private; share the public URI with peers who wish to register on your relay.

### Verify end‑to‑end encryption

You can confirm that messages are encrypted end‑to‑end by capturing traffic between two relays with a tool like `tcpdump` and inspecting the payload. You should see only Noise‑formatted ciphertext, not plaintext OCapN messages.

```bash
sudo tcpdump -i any -w relay.pcap port 443
```

After stopping the capture, open `relay.pcap` in Wireshark and look for the Noise handshake pattern. If you see only random‑looking bytes after the handshake, E2EE is active.

### Contribute or test

* **Report bugs** – The relay implementation is still labeled alpha. Any crashes, unexpected behavior, or performance regressions are valuable feedback.
* **Help with specifications** – The team is drafting formal specs for the relay protocol. Reviewing drafts and suggesting clarifications can accelerate cross‑implementation compatibility.
* **Experiment with other netlayers** – When support for additional netlayers (e.g., plain TCP, QUIC) lands, try them out and share performance metrics.

### Stay up to date

Because the OCapN draft is evolving, keep an eye on the project’s blog and repository releases. Subscribe to the mailing list or follow the maintainers on their preferred channels to receive notifications about breaking changes or new client libraries.

## Key takeaways

* Spritely Goblins 0.19.0 brings true end‑to‑end encryption to OCapN relays using the Noise Protocol, eliminating the relay’s ability to read or modify traffic.
* The relay network is federated and stateless, allowing seamless migration between servers and reducing data‑storage liabilities.
* Minimal resource demands make the relay suitable for cheap VPS hosts or home machines, encouraging a more decentralized infrastructure.
* A new `goblins` CLI simplifies relay deployment, but the implementation is still alpha and currently supports only WebSocket and Tor netlayers.
* Specification changes introduce breaking client updates; the Racket implementation lags behind, so interoperability may be limited for now.  

By understanding these developments and experimenting with a personal relay, Linux and security enthusiasts can contribute to a more private, federated communication ecosystem.
