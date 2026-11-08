# Getting Started

`oms4web` is a responsive password manager designed to pair seamlessly with the [OneMoreSecret](https://github.com/stud0709/OneMoreSecret) Android application.

You can use `oms4web` on desktop computers and mobile devices.

---

## Desktop vs. Mobile Experience

The interface and workflows adapt automatically based on your operating environment:

| Feature | Desktop Browser | Android Device (Browser / PWA) |
| :--- | :--- | :--- |
| **Decryption Workflow** | Displays animated QR code sequences or uses [Nostr Connection](Nostr-Connection) | Direct Android intent invocation (HTTPS intent bridge with the OMS payload in the `m` extra) to open OneMoreSecret with one tap |
| **Secret Transfer** | Scans QR codes or sends via Nostr relay | Direct app integration |
| **Appearance** | Full multi-column card layout with quick action buttons | Responsive single-column mobile view |

![Mobile Appearance](images/mobile_appearance.jpg)

- **On Mobile:** The Webhook button ![](images/webhook.png) triggers OneMoreSecret directly via Android intents whenever an item needs to be decrypted or auto-typed.
- **On Desktop:** Click the QR button ![](images/qr-code.png) to display an animated QR code sequence for scanning by OneMoreSecret, or pair over [Nostr](Nostr-Connection) for wireless one-click decryption.

---

## ⚠️ Important: Backup Your Data

`oms4web` runs entirely locally in your browser. All vault data is stored in the browser's **IndexedDB**.

> [!WARNING]
> If you clear your browser history, cache, or site data, **your IndexedDB vault will be permanently erased**. Always keep an exported backup of your vault!

- **Export Backup:** Click the **Download** button ![](images/download.png) in the top toolbar at any time to save an encrypted (`.oms`; legacy `.oms00` imports are supported) or plain (`.json`) backup.
- **Import / Restore Backup:** Click the **Upload** button ![](images/upload.png) in the top toolbar to restore a previously saved backup.
- **Merge Vaults:** Use the **Merge** button ![](images/git-merge.png) to merge entries from another file without overwriting your current vault. See [Import & Merge](Import-and-Merge).

---

## Initial Setup: Configuring Your Public Key

To enable encryption for entries and workspace locking, you need to configure your OneMoreSecret **RSA Public Key** in `oms4web`:

1. Open the **Settings** dialog ![](images/settings.png) from the top toolbar.
2. In OneMoreSecret on your Android device:
   - Navigate to **⋮ (Menu) → Settings → Private Keys**.
   - Long-press your private key entry in the list.
   - Choose **Export Public Key**.
   - **On Android:** Copy and paste the public key string into `oms4web`.
   - **On Desktop:** Use OneMoreSecret's [Auto-Type](https://github.com/stud0709/OneMoreSecret/blob/master/autotype.md) feature to type the key directly into the settings field.
3. Save settings.

> [!NOTE]
> **Can `oms4web` decrypt my data with this public key?**  
> **No.** The public key is part of asymmetric RSA cryptography. It can only be used to **encrypt** data for you. Only the corresponding private key on your OneMoreSecret mobile device can **decrypt** your data.

### Using oms4web without a Public Key
You can still use `oms4web` without configuring a public key. However:
- In-place password generation and encryption within the browser will not be available.
- For password fields, you will only be able to enter pre-encrypted values generated directly in OneMoreSecret (bare Base64 with decoded `%OMS-`, or existing `oms00_...`).
- The workspace database as a whole will not be encrypted.

---

## Password Generator & Encryption Modes

- When the built-in password generator is enabled, generated passwords remain in memory and are encrypted with your public key upon saving.
- If you prefer zero exposure in the browser, leave the password generator disabled and generate encrypted passwords directly in OneMoreSecret before entering them into `oms4web`.
- To learn more about vault encryption levels and protection modes, see [Workspace Security & Protection](Workspace-Security-and-Protection).

---

## Progressive Web App (PWA) Installation

`oms4web` is a fully compliant Progressive Web App (PWA) with offline capabilities. Installing it as an app provides:
- A standalone window without browser navigation clutter.
- Offline access even when there is no internet connection.
- Tighter integration with desktop and mobile operating systems.

To install:
- **Chrome / Edge / Brave (Desktop):** Click the install icon in the address bar or select **Install oms4web** from the browser menu.
- **Android Chrome:** Tap the browser menu (⋮) and choose **Add to Home screen** or **Install app**.

## Coordinated update

Update the Android peer before generating new ciphertext. Save edits and finish pending key exchanges, then choose **Reload** in the PWA update prompt. See [OMS v1 transition](Protocol-Transition).
