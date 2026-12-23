Last updated: 23 December 2026 · Versions: Android app 1.0.32 · Password Manager extension 5.45.36 · Privacy Shield 9.7.7

Applies to:

- BABASITARAM PRO — Ultimate Privacy Shield (build 9.7.7)
- BABASITARAM PRO Password Manager (extension 5.45.36)
- BSRPRO Vault Android App (APK 1.0.32)
- BSRPRO Digital Khata (separate data flow, see privacy.html)
- Developer: VIKRAM SINGH RAJPUT

---

## 🔒 Our Commitment

**The Password Manager vault is local by default. Cloud Backup is optional and off by default. When it is on, the vault is encrypted on your device before upload, and the server cannot read it. The master password never leaves your device.**

The extension stores data with `chrome.storage.local`. The Android app keeps an encrypted vault file on the device (AES-256-GCM, key derived from the master password with PBKDF2-HMAC-SHA256, 600,000 iterations).

We do **not** collect:
- ❌ Browsing history
- ❌ Usage statistics or analytics
- ❌ Cookies or readable credentials
- ❌ Health, financial or location data

---

## 📌 What Data Is Stored, And Where

Locally on your device:
- Settings and preferences
- Whitelist / fireproof sites (Privacy Shield)
- Vault entries: logins, notes, cards, identities, files, TOTP — encrypted at rest
- Unlock data: master password (never stored in clear); PIN (extension only, wrapped with AES-GCM); recovery key (Android only) — local only, never transmitted
- Activity log and local statistics

---

## ☁️ Optional Cloud Backup (encrypted)

- **Encryption before upload:** AES-256-GCM; key from the master password with PBKDF2-HMAC-SHA256, 600,000 iterations (old extension vaults at 310,000 or 100,000 are upgraded when opened).
- **The master password and PIN are never sent.** The server cannot read entry titles, usernames, passwords, notes or files.
- **What the server can see:** email address; Supabase user id and access token; the encrypted object `<user id>/vault.r<revision>.<time>.<random>.bsrpro`; readable metadata `version`, `updatedAt`, `checksum`, `deviceId`, `entryCount`, `appVersion`, plus `revision` and `updated_at` in the pointer table. A legacy `vault.meta.json` and `compat.json` can also exist.
- **Protection against an old copy:** compare-and-swap on revision, a local chain of accepted revision/checksum pairs, and a warning plus frozen highest revision on replay. A hostile server can still serve or delete an old copy; the client can only warn.
- **Sign-in:** 8-digit one-time code by email (Supabase OTP).
- **Delete:** turning Cloud Backup off stops future syncs but does not delete the stored copy. Email babasitarampro@gmail.com to request server deletion.

---

## 🌐 Network Requests

1. **Filter lists (Privacy Shield only):** EasyList, EasyPrivacy and uBlock Origin Annoyances from `easylist.to` and `raw.githubusercontent.com`. No personal data.
2. **Cloud Backup (optional):** Supabase only, and only when enabled.
3. **Breach check:** only the first 5 characters of the SHA-1 hash of a password go to `api.pwnedpasswords.com/range/`. The password is never sent.

---

## 🔑 Android Permissions

Eight permissions, each with one reason:
- `USE_BIOMETRIC`, `USE_FINGERPRINT` — optional fingerprint/face quick unlock
- `VIBRATE` — vibration feedback
- `POST_NOTIFICATIONS` — local notifications only
- `INTERNET` — optional Cloud Backup and breach check
- `ACCESS_NETWORK_STATE` — online check before those requests
- `READ_CONTACTS` — Contacts Import only
- `CAMERA` — 2FA QR scan only; image not saved

The Autofill service and Quick Settings tile are off until the user enables them.

---

## 📒 Digital Khata

Digital Khata uses Firebase Authentication, Cloud Firestore and EmailJS. It is a separate module from the Password Manager. No complete source review of Digital Khata exists.

---

## 📬 Contact

babasitarampro@gmail.com — VIKRAM SINGH RAJPUT — https://github.com/ramhardamp/bsrpro
