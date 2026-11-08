# Import & Merge

The **Merge** feature in `oms4web` allows you to import credentials from external files or other vaults directly into your active workspace **without replacing or deleting your existing entries**.

---

## Supported File Formats

| Format | Extension | Description |
| :--- | :--- | :--- |
| **oms4web JSON** | `.json` | Unencrypted standard oms4web vault export. |
| **Encrypted oms4web** | `.oms` | Asymmetrically encrypted oms4web vault export. You will be prompted to decrypt it before the merge completes. |
| **KeePass XML** | `.xml` | KeePass 2.x XML export format. |

---

## How to Merge Vaults

1. Click the **Merge** button ![](images/git-merge.png) in the top toolbar.
2. Select the file you wish to import (`.json`, `.oms`, or `.xml`).
3. If the file is an encrypted `.oms` file, `oms4web` displays the decryption dialog (via QR, Android Intent, or [Nostr](Nostr-Connection)). Once decrypted, the merge flow proceeds automatically.
4. A **Merge Confirmation Dialog** appears:
   - Displays the total number of entries found in the file.
   - Allows you to assign a **Tag for merged entries** (a default tag like `merged_YYYY_MM_DD` is prefilled).
5. Click **Confirm Merge**.

---

## KeePass XML Import Details

When importing a KeePass 2.x XML export:

- **Group Hierarchy to Tags:** KeePass group folder hierarchies are converted into searchable hashtags in `oms4web`.
- **Revision History:** Full entry history chains stored in KeePass are preserved and mapped to `oms4web` historical snapshots.
- **Protected Fields:** If a KeePass entry contains protected strings (`ProtectInMemory="True"`), `oms4web` requires **"Password generator & encryption"** to be enabled in Settings so it can encrypt them with your public key upon import.

---

## Collision & Duplicate Behavior

- **ID Collisions:** If an incoming entry shares an internal UUID with an existing entry in your vault, `oms4web` automatically generates a new unique identifier for the imported entry.
- **Similar Entries:** `oms4web` preserves all entries as distinct items and does not perform destructive deduplication. You can filter by the assigned `merged_...` tag to review newly added entries.

---

## Troubleshooting

- **"Unknown file format, cannot merge":** The file does not conform to supported `.json`, `.oms`, or KeePass `.xml` schemas.
- **"Cannot merge KeePass XML":** Enable **Password generator & encryption** in Settings and ensure a valid RSA public key is configured.

Legacy `.oms00` exports remain importable. V1 files are also recognized by their `%OMS-` binary marker after renaming. Unlock a legacy vault and save it to write the managed vault in v1; stored encrypted field values and history are preserved.
