# Nostr Connection

Pair oms4web with OneMoreSecret to unlock encrypted vaults and send encrypted secrets through Nostr relays.

## Pairing

1. Configure your RSA public key in **Settings**.
2. Enable **Expert Mode → Nostr Relay Pairing** and configure `wss://` relays if needed.
3. Click the pairing icon and scan the animated QR sequence with the updated Android app.
4. Compare the topic prefixes, then accept pairing on your phone.
5. OneMoreSecret sends an encrypted `paired` acknowledgment. The modal closes and the toolbar icon indicates the active connection.

![Pairing](images/nostr_pairing_1.png)

## Daily use

Use **Unlock via OneMoreSecret** for a stored encrypted vault or imported `.oms`/legacy `.oms00` vault, then approve the phone's biometric prompt. The pending key request and response are correlated before decryption. The Radio action sends an already encrypted secret; the PIN action sends an RSA-encrypted PIN envelope. QR and Android intent workflows remain available.

## Session storage

The browser stores the topic, PSK, Nostr signing key, relays, transport version and expiry in local storage. A valid v1 session resumes after reload. Old transport sessions and stale pairings are cleared; re-pair when needed. Use the connected toolbar icon or the phone's **Clear** action to disconnect. Replay state survives browser restarts for the accepted freshness window.

## Transport and compatibility

Pairing is an RSA-encrypted application-10 envelope containing a random topic, 256-bit PSK, transport version, relay list, request timeout and session cleanup TTL. A configured RSA public key is required. Update both peers and recreate old pairings. OneMoreSecret sends one encrypted `paired` acknowledgment; there is no ping/pong handshake.

Kind-25000 events carry PSK-encrypted, versioned payloads. AES-GCM authenticates the topic, signed sender public key and timestamp. Event signatures are checked, and the accepted timestamp window is now−60 through now+30 seconds. Authenticated UUID message IDs prevent duplicate operations. Key responses must match a pending request; a raw paired AES key is accepted only inside authenticated transport for that request. Secret messages remain RSA-encrypted inside the transport.

The default request timeout is 120 seconds. The separate 24-hour session expiry clears stale pairings on use/resume; it is a convenience feature. Android and the PWA persist replay state before dispatch; Companion holds it for the lifetime of its active pairing. Relays can observe topics, timing and signed sender keys, and can delay or drop delivery.

See the [wire specification](https://github.com/stud0709/OneMoreSecret/blob/master/docs/protocol-v1.md) and [OMS v1 transition](Protocol-Transition).
