# Architecture & Development

This document provides a technical guide for developers, contributors, and technical users interested in understanding the inner workings of `oms4web`.

---

## Tech Stack

- **UI Framework:** [React 18](https://react.dev/) + [TypeScript](https://www.typescriptlang.org/)
- **Routing:** [React Router](https://reactrouter.com/) (using `HashRouter` for GitHub Pages compatibility)
- **UI Components:** [shadcn/ui](https://ui.shadcn.com/) built on [Radix UI](https://www.radix-ui.com/) primitives
- **Styling:** [Tailwind CSS](https://tailwindcss.com/) + `tailwindcss-animate`
- **Cryptography:** Standard [Web Cryptography API](https://www.w3.org/TR/WebCryptoAPI/) (W3C WebCrypto) + [nostr-tools](https://github.com/nbd-wtf/nostr-tools)
- **Persistence:** [IndexedDB](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API) via the lightweight `idb` library
- **QR Utilities:** `qrcode.react` with custom segment chunking
- **PWA & Offline:** [Vite Plugin PWA](https://vite-pwa-org.netlify.app/) + [Workbox](https://developer.chrome.com/docs/workbox/)
- **Build Tooling:** [Vite](https://vitejs.dev/) with SWC compiler

---

## System Architecture

```mermaid
graph TB
    subgraph Browser["Browser Client Environment"]
        UI["React UI (Pages & Dialogs)<br>shadcn/ui + Tailwind CSS"]
        StateHook["Vault Hook (`useEncryptedVault`)<br>State Machine & Domain Logic"]
        NostrCtx["Nostr Context (`NostrContext`)<br>WebSockets & Reconnection Manager"]
        CryptoLib["Crypto Engine (`src/lib/*`)<br>WebCrypto, RSA-OAEP, AES-GCM (legacy CBC reads), PBKDF2"]
        IDB["IndexedDB (`idb`)<br>Encrypted Vault, Key Requests, Quick Unlock"]
        SW["Service Worker (`sw.ts`)<br>Workbox Offline Asset Cache"]
    end

    subgraph External["External Ecosystem"]
        OMSApp["OneMoreSecret Android App<br>(Master Private Keys)"]
        NostrRelays["Nostr Relays<br>(WebSocket Event Transport)"]
    end

    UI --> StateHook
    UI --> NostrCtx
    StateHook --> CryptoLib
    StateHook --> IDB
    NostrCtx --> NostrRelays
    NostrCtx --> CryptoLib
    UI -. QR / Intent .-> OMSApp
    NostrRelays <--> OMSApp
```

---

## Project Structure

```text
oms4web/
├── public/                # Static assets, web manifest, icons
├── src/
│   ├── components/        # React UI components and feature dialogs
│   │   ├── ui/            # Radix UI / shadcn primitives
│   │   ├── AirGapQrDialog.tsx
│   │   ├── DecryptQrDialog.tsx
│   │   ├── NostrPairingDialog.tsx
│   │   ├── PasswordCard.tsx
│   │   ├── PasswordForm.tsx
│   │   ├── PinUnlockDialog.tsx
│   │   └── SettingsDialog.tsx
│   ├── contexts/          # React contexts (NostrContext.tsx)
│   ├── hooks/             # Custom hooks (useEncryptedVault, useNostr, use-toast)
│   ├── lib/               # Domain logic and crypto utilities
│   │   ├── base64.ts      # Custom Base64 conversions
│   │   ├── constants.ts   # Enums, App IDs, defaults
│   │   ├── crypto.ts      # RSA/AES envelopes & byte manipulation
│   │   ├── db.ts          # IndexedDB schema and object stores
│   │   ├── fileEncryption.ts # Workspace .oms encryption & parsing
│   │   ├── keyRequest.ts  # Key Request/Response protocol
│   │   ├── nostrUtil.ts   # Nostr session manager & WebSockets
│   │   └── qrUtil.ts      # QR sequence generator and chunking
│   ├── pages/             # Route pages (Index.tsx, NotFound.tsx)
│   ├── types/             # TypeScript domain models
│   ├── App.tsx            # App router & providers
│   ├── main.tsx           # Entry point & SW registration
│   └── sw.ts              # Workbox Service Worker
├── vite.config.ts         # Vite build configuration
└── package.json
```

---

## Local Development Workflow

### Prerequisites
- Node.js (v18 or higher recommended)
- npm or pnpm

### Getting Started

```bash
# 1. Clone repository
git clone https://github.com/stud0709/oms4web.git
cd oms4web

# 2. Install dependencies
npm install

# 3. Start local development server
npm run dev
```

The dev server starts on [http://localhost:8080](http://localhost:8080) with hot module reloading.

### Building for Production

```bash
# Build production bundle to dist/
npm run build

# Preview production build locally
npm run preview
```

### Deployment

Deployment to GitHub Pages is automated via `gh-pages`:

```bash
npm run deploy
```

## Versioned wire codec and persistence

`src/lib/protocol.ts` implements binary `%OMS-` framing, authenticated 64-KiB records and encrypted application/version dispatch. `crypto.ts` retains v0 readers, including normal Java CBC and historical PWA double-padding. `nostrTransport.ts` binds sender/topic/time and persists replay IDs before dispatch; `nostrUtil.ts` correlates pending requests.

Vault saves are serialized. A vault and its quick-unlock wrapper are committed in one IndexedDB transaction; export encryption has no storage side effects. Existing field/history ciphertext remains unchanged. Service-worker activation uses an explicit update prompt.

Run `npm test` for shared Java/WebCrypto fixtures and rejection cases, `npm run typecheck`, and `npm run build`. To produce JVM interop input, set `OMS_INTEROP_OUT` to a temporary JSON path before running tests. See the [specification](https://github.com/stud0709/OneMoreSecret/blob/master/docs/protocol-v1.md).
