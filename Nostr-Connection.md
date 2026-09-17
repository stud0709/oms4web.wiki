# Nostr Connection

The **Nostr Connection** feature in `oms4web` provides real-time, wireless communication between your browser and the [OneMoreSecret](https://github.com/stud0709/OneMoreSecret) Android app via Nostr relays.

By pairing `oms4web` with OneMoreSecret over Nostr, you can unlock encrypted workspaces, send secrets, and exchange cryptographic keys seamlessly without needing to scan QR codes or copy-paste text between devices.

---

## Why Nostr?

In a standard desktop setup, communicating with a mobile app usually requires one of the following:
1. **Air-Gap QR Scanning:** Scanning animated QR codes on your monitor with your phone's camera, then scanning or typing a response back.
2. **Centralized Server:** Running a proprietary sync server or cloud relay backend, which introduces trust and infrastructure costs.

Nostr provides a decentralized, serverless alternative:
- **No Custom Backend:** Uses open, public Nostr relays (`wss://...`).
- **End-to-End Encrypted:** Payloads sent over relays are already wrapped in OneMoreSecret RSA/AES cryptographic envelopes. Relays never see plaintext.
- **Persistent Pairing:** Once paired, the session reconnects automatically on page load.
- **Frictionless Unlocking:** Unlock your encrypted workspace with a single click in the browser and biometric confirmation on your phone.

---

## How It Works

### High-Level Architecture

```mermaid
sequenceDiagram
    autonumber
    participant Browser as oms4web (Browser)
    participant Relay as Nostr Relays (WebSockets)
    participant OMS as OneMoreSecret (Android)

    Note over Browser,OMS: 1. Initial Pairing
    Browser->>Browser: Generate random 256-bit Topic ID & Nostr Keypair
    Browser->>Browser: Display Animated Pairing QR (App ID 10)
    OMS->>Browser: Scan Pairing QR Code
    OMS->>Relay: Subscribe to Topic #t filter & Send Ping
    Relay->>Browser: Relay Ping event
    Browser->>Relay: Respond with Pong
    Note over Browser,OMS: Session Paired & Persisted in localStorage

    Note over Browser,OMS: 2. One-Click Workspace Unlock
    Browser->>Relay: Publish KEY_REQUEST_PAIRING (Kind 25000, App ID 11)
    Relay->>OMS: Deliver Key Request
    OMS->>OMS: Biometric prompt & Decrypt AES Key with Private RSA Key
    OMS->>Relay: Publish KEY_RESPONSE with Decrypted Key
    Relay->>Browser: Deliver Key Response
    Browser->>Browser: Decrypt & Display Vault Data
```

### Technical Protocol Details

- **Event Kind:** Custom application-specific Nostr events use **Kind `25000`**.
- **Topic Channel (`#t` tag):** Communication takes place under a dedicated 256-bit cryptographically random hexadecimal topic identifier. Relays filter events using `{"kinds": [25000], "#t": ["<topicHex>"]}`.
- **Pairing Message Format (App ID `10`):**
  Serialized using `OmsDataOutputStream` matching OneMoreSecret specifications:
  1. `Application ID` (unsigned short = `10`)
  2. `Topic ID` (UTF-8 byte array hex string)
  3. `TTL` in seconds (unsigned short)
  4. `Relay Count` (unsigned short)
  5. `Relay URLs` (list of UTF-8 strings)
  The payload is prefixed with `oms00_` and encoded as a base64 QR sequence.
- **Key Request / Response (App ID `11`):**
  When unlocking a vault, `oms4web` sends an ephemeral key request with `req_id` and receives a `KEY_RESPONSE` with matching `reply_to` tags.
- **Multi-Relay Redundancy & Auto-Reconnect:**
  `oms4web` connects to multiple relays concurrently. If a WebSocket connection drops, a resilient auto-reconnect timer automatically re-establishes the subscription.
- **Event Expiration (NIP-40):**
  All events include an `expiration` tag (default 24 hours) to prevent message accumulation on relays.

---

## Setting Up Nostr Pairing

### 1. Enable Nostr in Settings

1. Open **Settings** (gear icon in the top navigation bar).
2. Toggle **Expert Mode** on.
3. Under Expert Mode, toggle **Nostr Relay Pairing** on.

![Settings](images/settings.png)

### 2. Configure Relays (Optional)

`oms4web` comes pre-configured with reliable public Nostr relays:
- `wss://relay.damus.io`
- `wss://nos.lol`
- `wss://relay.snort.social`
- `wss://nostr.mom`

You can add custom private or public relays, remove existing ones, or click **Reset Defaults** at any time.

### 3. Pair with OneMoreSecret

1. On the main vault screen, click the **Nostr Cloud / Pairing** icon in the toolbar.
2. An animated QR code modal will appear showing the pairing sequence, relay connection indicators, and the **Topic Prefix** (e.g. `a1b2c3d4...`).
3. Open **OneMoreSecret** on your Android device and scan the animated QR code sequence.
4. Verify that the topic prefix shown in OneMoreSecret matches the one displayed on your desktop screen, then tap **Accept pairing**:

![Scanning Pairing Code](images/nostr_pairing_1.png)

5. OneMoreSecret parses the topic and relay list, joins the relay channel, and transmits a `ping` handshake event.
6. `oms4web` receives the ping, sends a `pong` reply, and automatically closes the pairing modal with a confirmation notification: *"Connected to OneMoreSecret via Nostr"*.
7. The toolbar icon turns green to indicate an active pairing, and OneMoreSecret displays the active Nostr connection badge:

![Pairing Active in OneMoreSecret](images/nostr_pairing_2.png)

---

## Daily Workflows

### 1. One-Click Workspace Decryption

When opening an encrypted workspace (`.oms00` or encrypted IndexedDB vault):

1. The unlock dialog displays a green **"Unlock via OneMoreSecret"** button.
2. Click **Unlock via OneMoreSecret**.
3. `oms4web` transmits the key request over Nostr relays to OneMoreSecret.
4. Your Android device prompts you to authorize the request (e.g. fingerprint or PIN).
5. OneMoreSecret sends back the decrypted key.
6. `oms4web` automatically decrypts and displays your vault.

*(You can still fall back to scanning QR codes or entering key responses manually at any time).*

### 2. Sending Passwords and Secrets Directly

When browsing your vault on desktop:

1. Each password card shows a **Radio** icon next to the password or custom field.
2. Click the **Radio** icon.
3. The encrypted secret is sent directly to OneMoreSecret over Nostr without displaying a QR code.

### 3. Sending PIN for PIN-Locked Workspaces

If your vault uses **PIN Lock** mode:

1. Open the PIN unlock dialog.
2. Click **Send PIN to OneMoreSecret**.
3. OneMoreSecret decrypts the PIN envelope and displays the 6-digit PIN on your phone screen so you can unlock the vault.

---

## Disconnecting & Session Persistence

- **Session Persistence:** Pairing credentials (topic ID, relay list, Nostr secret key) are stored in your browser's `localStorage` (`oms4web_nostr_pairing`). When you reload `oms4web`, it automatically reconnects to the configured relays and resumes the paired session.
- **Disconnecting from oms4web:** Click the green connected cloud icon in the top toolbar to disconnect from relays and clear the stored pairing from your browser.
- **Disconnecting from OneMoreSecret:** Tap `Clear` to the right of the Nostr pairing badge on your phone's screen.

---

## Security & Privacy Considerations

| Aspect | Guarantee |
| :--- | :--- |
| **Relay Trust** | Relays are treated as untrusted message carriers. They cannot inspect, alter, or forge secrets. |
| **Payload Encryption** | Every secret and key request is encrypted with OneMoreSecret's RSA-OAEP / AES-GCM envelopes before being sent to relays. |
| **Channel Secrecy** | Topic IDs are 256-bit cryptographically random numbers known only to the browser and the paired OneMoreSecret app. |
| **Event Lifetime** | Ephemeral Kind `25000` events are stamped with expiration timestamps (TTL) and discarded by relays after expiration. |
| **Local Key Storage** | The ephemeral Nostr session private key only controls Nostr event signing on the relay layer. It has **no capability to decrypt your vault data or passwords**. |
