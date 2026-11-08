# Workspace Security & Protection

`oms4web` provides flexible, multi-layered security controls to protect your credentials in the browser without requiring a backend server.

---

## Security Philosophy & Threat Model

Traditional cloud password managers store your encrypted vault on third-party servers. `oms4web` takes a local-first, air-gap-compatible approach:

- **No Backend:** All logic executes client-side in the browser using the standardized W3C [Web Cryptography API](https://www.w3.org/TR/WebCryptoAPI/).
- **Decentralized Cryptography:** Your master private keys are stored exclusively in hardware-backed secure storage on your OneMoreSecret mobile device. They never touch the browser.
- **Asymmetric Encryption:** `oms4web` only requires your **RSA Public Key**. The public key can encrypt data, but it is mathematically impossible to decrypt data using the public key alone.

---

## Workspace Protection Modes

| UI setting | Persistent browser storage | Unlock behavior on desktop |
|---|---|---|
| None | JSON vault; individually encrypted fields can remain protected | Opens directly |
| Quick Unlock | RSA-encrypted vault and locally wrapped AES key | PIN screen on startup and lock |
| Lock Workspace | RSA-encrypted vault | Phone key exchange on startup; PIN for session locks |
| Encrypt Local Storage | RSA-encrypted vault | Phone key exchange on startup and lock |

PIN screens encrypt the in-memory vault with AES-GCM using a key derived from a six-digit PIN. The PIN is sent in an RSA-encrypted OMS message for phone decryption. On Android devices, the browser uses the phone decryption flow for PIN/quick-unlock modes. A locally stored quick-unlock key provides convenience; it does not require a fresh phone key exchange to decrypt the matching vault.

## Field Protection and Compatibility

Passwords and protected custom fields are independent OMS secrets. New fields use bare Base64 with a decoded `%OMS-` v1 marker; existing `oms00_` fields and history stay unchanged. Field encryption depends on the password-generator/encryption setting and whether a value is already encrypted. Generating plaintext in the browser temporarily exposes it to browser memory; generating it on the phone keeps that step on the phone.

New output uses RSA-OAEP-SHA256, explicit MGF1-SHA256 with an empty label, and AES-256-GCM records. Application IDs and application versions are encrypted with the secret. Legacy CBC/GCM artifacts remain readable with their recorded parameters. See [OMS v1 transition](Protocol-Transition).

## Storage and Updates

An encrypted vault and its quick-unlock wrapper are saved in one IndexedDB transaction. Export encryption does not change the stored wrapper. A successful unlock/save rewrites the managed vault in v1 while preserving existing ciphertext fields and history. Finish edits and key exchanges before accepting the PWA update prompt, and keep exported backups.
