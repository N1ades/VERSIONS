# Nyades FT — Personal Data & Privacy Policy

**Effective & last updated:** 2026-12-28  
**Applies to:** Nyades FT (Windows x64, Linux x86_64 AppImage, and Unity Editor package)

**Localized web versions:** [English](https://n1ades.github.io/VERSIONS/FT/privacy/en/) · [Русский](https://n1ades.github.io/VERSIONS/FT/privacy/ru/) · [日本語](https://n1ades.github.io/VERSIONS/FT/privacy/ja/) · [한국어](https://n1ades.github.io/VERSIONS/FT/privacy/ko/)

---

## Summary at a Glance

- **Local-first by default:** Webcam video and optional Microphone Visemes audio are processed strictly on your PC. Under default settings, neither video nor audio is saved to disk or uploaded.
- **No accounts, ads, or third-party trackers:** Nyades FT requires no login and bundles no advertising or analytics SDKs.
- **Optional data donation is OFF by default:** Only if you manually enable **Settings → Help improve tracking** does Nyades FT send **public-key encrypted cropped face images** and tracking metadata to improve tracking models.

---

## 1. Local-Only Processing (Default Mode)

Under default settings, all face-tracking and audio-viseme processing stays strictly on your computer:

- **Webcam video:** Read into RAM and processed locally by built-in neural models (CPU via LiteRT / XNNPACK, or Windows GPU via ONNX Runtime / DirectML). Video frames are never recorded to disk and never transmitted over the network.
- **Microphone audio (Microphone Visemes, optional):** When enabled, 16 kHz mono audio is analyzed in real time in RAM to estimate 15 speech visemes for lip-sync. Raw audio is never saved to disk or transmitted anywhere.
- **Local output only:** Tracking parameters are sent only over local loopback (`127.0.0.1`) to VRChat (OSC / UDP) and/or VTube Studio (Plugin API WebSocket).
- **Virtual camera (optional):** Masks your face locally and outputs frames only to local apps on your PC (such as VRChat Selfie Expression).
- **Local settings & logs:** Stored solely on your device:
  - Windows: `%APPDATA%\com.user.nyades-vrchat-face-tracking` and `%LOCALAPPDATA%\com.user.nyades-vrchat-face-tracking`
  - Linux: `~/.config/com.user.nyades-vrchat-face-tracking`, `~/.local/share/com.user.nyades-vrchat-face-tracking`, and `~/.cache/com.user.nyades-vrchat-face-tracking`
  - All local settings, per-avatar presets, and logs can be wiped anytime via **Settings → Erase all app data**.

---

## 2. Standard Network Requests (Non-Biometric)

Even with data donation disabled, Nyades FT may make limited non-biometric HTTPS requests:

- **Update checks:** Queries version manifests and release metadata from `raw.githubusercontent.com/N1ades/VERSIONS`, `api.github.com/repos/N1ades/VERSIONS/releases`, and fallback `lab.nyades.dev`, and downloads update packages from `github.com/N1ades/VERSIONS/releases` when initiated. No face data or user identifiers are sent. Automatic checks can be turned off in **Settings → Updates → Off**.
- **Optional standalone OBS Virtual Camera installation (Windows):** Only when explicitly triggered by the user, downloads the official unmodified OBS Studio 32.2.2 portable archive from GitHub and verifies its SHA-256 checksum and publisher signature.
- **External links:** Clicking Discord, X/Twitter, store, or release buttons opens the target URL in your default browser.

---

## 3. Optional Data Donation ("Help improve tracking")

> **Strictly Opt-In (OFF by default):** When disabled, no donation worker thread runs, no samples are captured, and zero network requests are made.

### 3.1 What Data Is Collected When Enabled

- **Cropped face images (`384×384` JPEG):** Tightly cropped around the detected face (including eyes, eyebrows, nose, cheeks, mouth, and tongue) so training pipelines can train tongue, cheek, eye-closure, and expression models without geometric drift. Full camera frames and room background are discarded before encoding.
- **Numeric tracking & pose metadata:** Crop-space 478 facial landmarks, head orientation (`yaw`, `pitch`, `roll`), compact pose features (`cheek_pose16`, `eye_pose16`), current model predictions (`face_52`, `tongue_6`, `cheeks_10`), expression diversity tag (e.g. `auto_tongue_roll`, `auto_wink`, `auto_low_light`), average frame brightness, camera resolution, and app version.
- **Ephemeral session nonce:** A random per-session token kept strictly in RAM (rotated on restart or toggle off), used solely to keep frames from the same session separated between training and validation splits.

### 3.2 What Is Never Included

- Never includes full webcam frames, room background, screen captures, or microphone audio.
- Never includes your name, email, BOOTH / Discord / VRChat username, VRChat avatar ID, camera model/device name, OS username, hardware serial, or any persistent user/device identifier.
- *Network transport note:* As with any HTTPS request, transient connection metadata (such as IP address) is processed by Cloudflare and our reverse proxy solely for TLS termination, DDoS protection, and rate limiting. It is never stored inside donation bundles or linked to decrypted training samples.

### 3.3 End-to-End Public-Key Encryption & Zero-Knowledge Ingest

- **Memory-only client batching:** Buffered only in RAM (never written to your disk), throttled (minimum 8 s between samples, up to 16 samples/batch, minimum 3 min between uploads, max 6 batches/session, max 4 MiB/upload), and cleared immediately after upload or toggle off.
- **Client-side sealed-box encryption:** Before upload, every batch is encrypted in RAM using ephemeral **X25519 ECDH + HKDF-SHA256 + ChaCha20-Poly1305** (`NFTE` v1 authenticated envelope) with the developer's public key embedded in the app. Plaintext bytes are dropped immediately after sealing.
- **Zero-knowledge ingest server:** Sent to `https://lab.nyades.dev/ft-donations/v1/upload`, which runs inside an isolated read-only container with **no access to the private decryption key**. The server validates only the envelope header and size limits, saves opaque `.nfte` files (`chmod 0600`), and cannot decrypt or inspect bundle contents.
- **Offline decryption before training only:** The private key is stored strictly separately outside the ingest container and used only immediately prior to model training.

### 3.4 Purpose of Use, Storage & No Third-Party Sharing

- Used **exclusively** to train, calibrate, and evaluate Nyades FT face-tracking neural networks (tongue, cheek, eye-closure, expression, lighting, and head-angle robustness).
- Decrypted training batches may be stored and processed in the developer's private, access-controlled storage and GPU training environments (such as private Google Drive and Google Colab) solely for training Nyades FT models.
- **Never** sold, **never** shared with advertisers, data brokers, or unrelated third parties, **never** published publicly as raw face images, and **never** used for facial recognition, identity verification, or user profiling.
- Shipped Nyades FT model files contain only statistical neural network weights, never stored user photos.

---

## 4. Your Controls & Important Anonymity Notice

- **Stop anytime:** Turn off **Settings → Help improve tracking** at any time; sampling halts immediately and any unsent samples in RAM are wiped.
- **Erase local data:** Use **Settings → Erase all app data** to delete all local settings, avatar presets, and diagnostic logs.
- **Important notice on post-upload deletion:** Although cropped face images are sensitive / biometric-related visual data, Nyades FT intentionally attaches **no account, name, or persistent device ID** to donations. Because of this anonymity, once an encrypted batch is uploaded, we **cannot trace it back to a specific individual** to selectively retrieve or delete past uploads. Enable **Help improve tracking** only if you consent to contributing anonymized cropped face images under these terms.

---

## 5. Age Requirement & Consent

- Do **not** enable **Help improve tracking** if you are under **18 years old** (or below the applicable age of consent for image/biometric data processing in your jurisdiction).
- Do **not** enable data donation if other people who have not consented regularly appear in front of your webcam.

---

## 6. Policy Updates & Contact

We may update this policy as features or data-handling practices evolve; the latest version is always published here with an updated date at the top.

Questions or privacy inquiries can be directed to the developer (**Nyades**):

- Discord: https://discord.gg/wFjynVpjX8
- BOOTH: https://nyades.booth.pm/items/8922059
- GitHub: https://github.com/N1ades/VERSIONS
