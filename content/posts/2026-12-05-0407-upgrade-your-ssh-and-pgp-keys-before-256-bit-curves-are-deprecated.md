---
title: "Upgrade Your SSH and PGP Keys Before 256‑bit Curves Are Deprecated"
description: "Google’s plan to drop P‑256 ECDSA certificates signals a near‑term shift away from 256‑bit elliptic curves, so it’s time to audit and replace vulnerable SSH and PGP keys."
date: 2026-12-05T04:07:27+00:00
category: "Cybersecurity"
tags: ["ssh", "pgp", "key-management", "post-quantum", "linux"]
source_name: "sethmlarson.dev"
source_url: "https://sethmlarson.dev/how-to-find-and-upgrade-256-bit-curve-keys"
image: "https://live.staticflickr.com/4138/34826644234_74b6c1697d_b.jpg"
image_alt: "Little abacus in the server room"
image_credit: "Gael Varoquaux"
image_credit_url: "https://www.flickr.com/photos/66885349@N03"
image_source_url: "https://www.flickr.com/photos/66885349@N03/34826644234"
image_license: "BY 2.0"
image_license_url: "https://creativecommons.org/licenses/by/2.0/"
draft: false
ai_assisted: true
model: "openai/gpt-oss-120b"
---
## What happened  

Google announced that, starting in March 2027, any root or intermediate certificate that relies on the NIST P‑256 elliptic curve will be rejected by browsers. The decision was presented as a response to “expensive” attacks on 256‑bit curves and will affect roughly a quarter of web traffic.  

Root and intermediate certificates share a longevity characteristic with user‑controlled SSH and PGP keys: they are often kept for years, sometimes decades. While the Google change does not demand an immediate overhaul, the three‑month window before the deadline is a sensible period to audit and, if necessary, replace any long‑lived keys that still use P‑256, Ed25519, or Curve25519.

## Why it matters  

### 1. Cryptographic agility  
If a 256‑bit curve is compromised, any key that continues to use it becomes a weak link. An attacker who can solve the underlying discrete‑log problem could forge signatures, decrypt traffic, or impersonate you in SSH sessions and email exchanges.

### 2. Compatibility downstream  
Many services still accept older curves for SSH authentication. When major CAs stop trusting P‑256, the ecosystem will gradually shift toward larger curves (P‑384) or RSA‑4096 as stop‑gaps, and eventually toward post‑quantum algorithms such as ML‑DSA. Updating your keys now prevents a scramble later when service providers enforce newer policies.

### 3. Hardware and password‑manager constraints  
Modern hardware security keys (e.g., FIDO2 tokens) and password managers often limit the key types they can store. Knowing which keys you actually use helps you choose a format that both your hardware and the services you rely on support.

## What you can do  

### Step 1 – Identify vulnerable keys on your machine  

#### SSH keys registered with the agent  

```bash
ssh-add -L | grep -E 'ecdsa|ed25519|curve25519'
```

The command lists public keys currently loaded in the SSH agent. Any line that mentions `ecdsa`, `ed25519`, or `curve25519` indicates a key that may be using a 256‑bit curve.

#### PGP keys in your keyring  

```bash
gpg --list-keys --with-colons | awk -F: '$1=="pub"{print $2,$10}'
```

Look for entries that show `ecdsa` or `ed25519` in the algorithm column. RSA keys (e.g., 4096‑bit) are not affected by the current curve deprecation.

### Step 2 – Decide on a replacement algorithm  

* **Immediate stop‑gap:** RSA‑4096 is widely supported and not subject to the same curve concerns.  
* **Long‑term plan:** When your platform supports it, generate a post‑quantum key such as `mldsa44-ed25519` (still an IETF draft). Until then, the next safest elliptic‑curve choice is P‑384.

### Step 3 – Generate a new key  

#### RSA‑4096 (fallback)

```bash
ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_rsa_4096
```

*You will be prompted for a passphrase; choose a strong, memorable one.*

#### P‑384 (larger curve)

```bash
ssh-keygen -t ecdsa -b 384 -f ~/.ssh/id_ecdsa_p384
```

> **Note:** If you are using a hardware security key (`-sk`), the `-b` flag is ignored for Ed25519 and ECDSA‑SK keys. Verify the actual curve after generation:

```bash
ssh-keygen -lf ~/.ssh/id_ecdsa_p384
```

#### Post‑quantum (future‑proof)

When OpenSSH includes ML‑DSA support and your services accept it:

```bash
ssh-keygen -t mldsa44-ed25519 -f ~/.ssh/id_mldsa44
```

### Step 4 – Deploy the new key  

1. **Add to your SSH agent**  

   ```bash
   ssh-add ~/.ssh/id_rsa_4096   # or the file you generated
   ```

2. **Register the public key with remote services** (GitHub, GitLab, servers, etc.). Copy the contents of the `.pub` file and paste it into the service’s SSH key management UI.

3. **Update your password manager** (e.g., Bitwarden). If the manager only accepts Ed25519 or RSA, stick with those formats for now.

4. **Test the new key**  

   ```bash
   ssh -i ~/.ssh/id_rsa_4096 user@host.example.com
   ```

   Ensure you can log in without errors before removing the old key.

### Step 5 – Retire the old key  

* Remove it from the SSH agent:  

  ```bash
  ssh-add -d ~/.ssh/id_ecdsa_old
  ```

* Delete the private key files securely (overwrite before deletion if you’re paranoid).  

  ```bash
  shred -u ~/.ssh/id_ecdsa_old
  ```

* Revoke or delete the public key from any services that still list it.

### Step 6 – Repeat for PGP  

If you found P‑256 or Ed25519 keys in your GPG keyring, generate a new RSA‑4096 subkey or wait for a post‑quantum implementation:

```bash
gpg --quick-gen-key "Your Name <you@example.com>" rsa4096 sign,encrypt 0
```

Export the new public key and upload it to keyservers or share it with contacts. Then revoke the old subkey:

```bash
gpg --edit-key <key-id>
gpg> revkey <old-subkey-id>
gpg> save
```

## Key takeaways  

- Google’s upcoming rejection of P‑256 certificates signals a broader move away from 256‑bit elliptic curves.  
- SSH and PGP keys that rely on those curves should be audited now; the next three months is a practical window.  
- Use `ssh-add -L` and `gpg --list-keys` to locate vulnerable keys.  
- RSA‑4096 offers immediate compatibility; P‑384 provides a stronger elliptic‑curve alternative; ML‑DSA will be the post‑quantum path when supported.  
- After generating a replacement key, register it everywhere, test thoroughly, then securely retire the old key.  

By taking these steps today, you keep your remote logins and encrypted communications robust against emerging cryptographic threats and stay ahead of the curve—literally.
