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

`oms4web` supports three workspace protection modes configured under **Settings → Workspace Protection**:

```mermaid
graph TD
    A[Workspace Protection Modes] --> B[None]
    A --> C[PIN Lock / Quick Lock]
    A --> D[Full Workspace Encryption]

    B --> B1[Individual fields encrypted<br>Vault structure stored as plain JSON in IndexedDB]
    C --> C1[Vault encrypted with AES key<br>Key derived via PBKDF2 from 6-digit PIN<br>PIN sent to OneMoreSecret via QR/Nostr]
    D --> D1[Entire vault encrypted with RSA/AES envelope<br>Unlocking requires full Key Request/Response with OneMoreSecret]
```

### 1. Mode: None
- **How it works:** The vault schema and unencrypted metadata (titles, usernames, URLs, tags) are saved as structured objects in the browser's IndexedDB.
- **Field Protection:** Password fields and marked custom fields remain protected in-place with `oms00_` RSA envelopes.
- **Best for:** Convenience in low-risk desktop environments where you frequently look up metadata and only decrypt passwords when needed.

### 2. Mode: PIN Lock (Quick Lock)
- **How it works:**
  1. A random 6-digit PIN is generated.
  2. An AES encryption key is derived from the PIN using PBKDF2.
  3. The entire vault is encrypted with this AES key and saved in IndexedDB.
  4. The PIN is encrypted with your OneMoreSecret public key and rendered as a QR code or sent via Nostr.
  5. Upon reopening, OneMoreSecret decrypts and shows the 6-digit PIN, which you enter to unlock the vault.
- **Best for:** Balancing high speed with workspace protection during active work sessions.

### 3. Mode: Full Workspace Encryption
- **How it works:**
  1. The entire vault data (all entries, history, tags, and settings) is serialized and encrypted into an `oms00_` asymmetric RSA/AES envelope using your public key.
  2. Only the raw encrypted ciphertext is written to IndexedDB.
  3. To unlock, `oms4web` generates a `KEY_REQUEST` (App ID 4, 11, or 13).
  4. OneMoreSecret decrypts the AES envelope key using your private key and returns a `KEY_RESPONSE`.
  5. `oms4web` decrypts the vault into memory for the active browser session.
- **Best for:** Maximum security. If an attacker gains physical or software access to your browser's IndexedDB storage, they obtain only opaque ciphertext.

---

## Comparison of Protection Modes

| Feature | None | PIN Lock | Full Workspace Encryption |
| :--- | :--- | :--- | :--- |
| **IndexedDB State** | Plain JSON structure (fields encrypted) | AES encrypted with PIN-derived key | Full asymmetric RSA/AES ciphertext |
| **Metadata Protection** | Visible in IndexedDB | Encrypted in IndexedDB | Encrypted in IndexedDB |
| **Password Protection** | `oms00_` encrypted | `oms00_` encrypted | Fully encrypted |
| **Unlock Speed** | Instant | Fast (6-digit PIN) | Requires key response exchange |
| **Unlock Requirement** | None | PIN decrypted by OneMoreSecret | Key response from OneMoreSecret |

---

## Field-Level In-Place Encryption

Regardless of your workspace protection mode, `oms4web` supports in-place encryption for individual fields:

1. **Passwords:** Always encrypted when saved, unless explicitly configured otherwise.
2. **Custom Fields:** Can be toggled as **Protected** in the entry edit dialog. Protected custom fields are encrypted as separate `oms00_` payloads.
3. **Password Generator Considerations:**
   - When generating passwords within `oms4web`, the plaintext is temporarily handled in browser memory before being encrypted on save.
   - For ultra-high-security environments, you can generate passwords directly in the OneMoreSecret mobile app and copy or auto-type the `oms00_` ciphertext directly into `oms4web`.

---

## Cryptographic Parameters

`oms4web` uses parameters aligned with OneMoreSecret Java/Android cryptography:

- **RSA Transformation:** `RSA/ECB/OAEPWithSHA-256AndMGF1Padding` (Default, recommended) or `RSA/ECB/OAEPWithSHA-1AndMGF1Padding`.
- **AES Key Length:** 256 bits (AES-256), 192 bits, or 128 bits.
- **AES Transformations:**
  - `AES/CBC/PKCS5Padding` (Default for broad compatibility)
  - `AES/CBC/PKCS7Padding`
  - `AES/GCM/NoPadding` (Authenticated encryption with 12-byte IV)
- **Key Derivation (PIN Lock):** PBKDF2 with SHA-256, 100,000 iterations, and a random cryptographic salt.
