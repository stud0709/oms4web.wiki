# Welcome to the oms4web Wiki

See [OMS v1 transition](Protocol-Transition) for the coordinated upgrade, legacy compatibility and new output formats.

**oms4web** is a lightweight, client-side web-based password manager tightly integrated with the [OneMoreSecret](https://github.com/stud0709/OneMoreSecret) Android application.

🌐 **Live Web App:** [https://stud0709.github.io/oms4web/](https://stud0709.github.io/oms4web/)  
💻 **Source Code:** [https://github.com/stud0709/oms4web](https://github.com/stud0709/oms4web)  
📱 **OneMoreSecret Android App:** [https://github.com/stud0709/OneMoreSecret](https://github.com/stud0709/OneMoreSecret)

---

## What is oms4web?

`oms4web` provides an intuitive web interface for managing your credentials on desktop or mobile while keeping your master secrets safe inside the OneMoreSecret mobile app.

Unlike traditional password managers, **oms4web has zero backend servers**. All data stays in your browser's local storage (IndexedDB) and is encrypted using strong cryptographic primitives compatible with OneMoreSecret.

### Key Highlights

- **Zero-Backend Architecture:** 100% client-side application running completely in your browser.
- **Air-Gapped & Direct Workflows:**
  - **Desktop:** Generates animated QR-code sequences for air-gapped scanning by OneMoreSecret.
  - **Mobile:** Direct Android intent integration for one-tap decryption and auto-fill.
  - **Nostr Relay Pairing:** Wireless, real-time synchronization and one-click unlocking across devices without scanning QR codes.
- **Flexible Workspace Protection:** Multiple security tiers including in-place field encryption, PIN Lock with PBKDF2, and full asymmetric workspace encryption.
- **Advanced Vault Management:**
  - Dynamic cross-entry linking with JSONPath references (`oms4web://`).
  - Automatic revision history for entries.
  - Multi-format import and merge (`.json`, encrypted `.oms`/legacy `.oms00`, and KeePass `.xml`).
- **PWA Ready:** Installable as a Progressive Web App (PWA) with full offline support.

---

## Wiki Contents

Explore the guides below to get started and master oms4web:

1. **[Getting Started](Getting-Started)**  
   Step-by-step setup guide, OneMoreSecret pairing, public key configuration, and backup best practices.

2. **[Nostr Connection](Nostr-Connection)**  
   Real-time wireless communication between desktop browser and OneMoreSecret over Nostr relays (pairing, automated unlocking, instant secret push).

3. **[Workspace Security & Protection](Workspace-Security-and-Protection)**  
   Deep dive into encryption envelopes, threat models, workspace lock modes (None, PIN Lock, Encrypt), and in-memory security.

4. **[Cross-Entry References](Cross-Entry-References)**  
   How to reference fields between entries using `oms4web://` JSONPath expressions, reference mode, and locating source entries.

5. **[Entry History](Entry-History)**  
   How revision history works and how to inspect past versions of an entry.

6. **[Import & Merge](Import-and-Merge)**  
   Merging entries from JSON exports, encrypted `.oms` files (including legacy `.oms00` imports), and KeePass XML databases into your active vault.

7. **[Architecture & Development](Architecture-and-Development)**  
   Technical guide covering the React/Vite stack, WebCrypto implementation, data structures, and contributing.

---

> [!TIP]
> Keep encrypted `.oms` backups of your vault stored safely; legacy `.oms00` backups remain importable. A `.json` export is unencrypted and contains sensitive data. Clearing your browser data can erase the local vault in IndexedDB.
