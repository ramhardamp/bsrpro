# Security — BABASITARAM PRO

Last updated: 23 December 2026 · Versions: Android app 1.0.32 (versionCode 65) · Password Manager extension 5.45.36

This file is the single reference for security statements. Website pages link here instead of repeating different text.
Every statement below comes from the source code reviewed for this update. Where the code does not prove a claim, the claim is not made.

## Scope
- Android app (BSRPRO Vault)
- Browser extensions: Password Manager, Privacy Shield
- **Digital Khata is not covered here.** It uses online services (Firebase, EmailJS). See [privacy.html](https://ramhardamp.github.io/bsrpro/privacy.html). Only a partial source package was reviewed, so no complete review exists for it.

## Password Manager — how to unlock (verified in source)
- **Extension:** the master password always unlocks the vault. An optional **8-digit PIN** can unlock it too. After 5 wrong PIN tries the PIN is paused for 30 seconds; after 10 wrong tries the stored PIN is wiped. The stored PIN is wrapped with an AES-GCM key, not kept in clear (`src/pin.js`, `PIN_POLICY`). On Chrome on Windows with passkey support, Windows Hello (WebAuthn PRF) can replace the PIN; the fallback is the session-only 8-digit PIN.
- **Android:** the vault is unlocked with the **master password**. An optional quick unlock uses fingerprint, face or the device PIN: it releases a copy of the master password that is wrapped by the Android Keystore (`LockViewModel.kt`, `BiometricSessionKeyStore.kt`). The Android app has **no 8-digit vault PIN**; an "App PIN" can be attached to an entry for autofill.
- PIN policy above is the extension policy only.

## Android app — encryption (verified in source)
- Cipher: AES in GCM mode (`AES/GCM/NoPadding`), 256-bit key
- Key from master password: PBKDF2-HMAC-SHA256, 600,000 iterations, 16-byte salt
- Keys protected with Android Keystore (`AndroidKeyStore`, AES/GCM): master key, biometric session key, pending-save data
- No SCrypt or Argon2 is used
- Cleartext network traffic is disabled; `allowBackup` is false

## Android app — behaviour (verified in source)
- Screenshots / screen recording: blocked by `FLAG_SECURE` by default; the setting "Allow screenshots" (default off) can lift it
- Auto-lock default: 1800 seconds (30 minutes)
- Clipboard auto-clear options: Never, 15, 30, 60 seconds
- Encrypted backups use the master password. Plain CSV / JSON exports are **not encrypted**; the app shows a warning and asks for the master password first
- Auto-backup folder (if enabled): `Downloads/BSRPRO_Backups`
- Recovery key: exists in the Android app only. If the master password is lost and there is no backup and no recovery key, the vault cannot be opened.

## Android app — network activity
| Feature | Endpoint | What is sent | Optional |
|---|---|---|---|
| Cloud Backup | Supabase (`*.supabase.co`) | Email for the one-time code; encrypted vault object; readable metadata (see below) | Yes; off by default |
| Password breach check | `api.pwnedpasswords.com/range/` | First 5 characters of the SHA-1 hash of a password | Yes; the Breach page is off by default |

No other network use was found in the Android source reviewed.

## Android app — permissions (all eight, from the source manifest)
| Permission | Why |
|---|---|
| USE_BIOMETRIC | Fingerprint/face quick unlock of the wrapped master password |
| USE_FINGERPRINT | Same biometric prompt on older Android versions |
| VIBRATE | Vibration feedback for notifications and lock events |
| POST_NOTIFICATIONS | Local notifications only; no push server |
| INTERNET | Optional Cloud Backup, optional breach check, help pages |
| ACCESS_NETWORK_STATE | Check for a connection before a Cloud Backup or breach-check request |
| READ_CONTACTS | Contacts Import screen only (a name and phone number that the user picks) |
| CAMERA | 2FA QR scan only; image decoded in memory, not saved |

Autofill service and Quick Settings tile: protected by `BIND_AUTOFILL_SERVICE` and `BIND_QUICK_SETTINGS_TILE`; both off until the user enables them.

## Browser extensions (source reviewed)
- Password Manager (v5.45.36): vault and backup encryption AES-256-GCM with PBKDF2-HMAC-SHA256, **600,000 iterations** (old vaults at 310,000 or 100,000 open and are upgraded). Manifest permissions: storage, downloads, alarms, scripting, notifications, idle, contextMenus, offscreen, favicon; host access `<all_urls>` and `*://*.supabase.co/*`. The content security policy allows `api.pwnedpasswords.com` for the breach check.
- Password Manager network: optional breach check to `api.pwnedpasswords.com/range/` (5-character hash prefix); optional Supabase Cloud Backup.
- Cloud metadata (readable, not encrypted): `version`, `updatedAt`, `checksum`, `deviceId`, `entryCount`, `appVersion`, plus `revision` and `updated_at` in the pointer table; a legacy `vault.meta.json` and `compat.json` can also exist.
- Rollback protection: compare-and-swap on revision, a local chain of accepted revision/checksum pairs, and a warning plus frozen highest revision on a same-revision-different-checksum or replayed checksum. The client cannot stop a hostile server from serving or deleting an old copy.
- Privacy Shield 9.7.7 (developer's build record; 9.7.7 source not re-reviewed for this update):
  - Network: filter-list downloads from `easylist.to` (EasyList, EasyPrivacy) and `raw.githubusercontent.com` (uBlock Origin Annoyances); the New Tab shows a saved site's own `/favicon.ico`. No analytics, telemetry or crash-report endpoint was found by the code scan
  - No `chrome.storage.sync` and no sync permission (Cloud Sync removed in 9.7.0). Breach button only opens haveibeenpwned.com (no email collected or sent)
  - DNS-over-HTTPS: default off; the extension does not set DNS itself, it only opens the browser's settings page
  - Details: privacy.html

## Known limitations
- If you lose your master password and have no backup or recovery key, the vault cannot be recovered
- Root / tamper detection: the app does not claim any. A root-check class exists in the source but is not used by the interface
- Anyone who can unlock your phone and the app can see your vault
- No independent security audit has been published

## Verify a release
Release page: https://github.com/ramhardamp/bsrpro/releases/tag/v5.45.36

Required files and hashes (checked on 23 December 2026):

| File | Size | SHA-256 |
|---|---:|---|
| `BSRPRO-PM-VAULT-1.0.32-release-signed.apk` | 28,814,869 bytes | `a4bbaf15c02e8e309a3a1704b9390da4d4d9970cc0879cc9c46b2b6ada7c0637` |
| `BSRPRO-Chrome-5.45.36-dropfix.zip` | 709,933 bytes | `6156ef62d4dc36df82951201e850fdb0faf2c1aa95506d1bf0868e37c0cf1543` |
| `BSRPRO-Firefox-5.45.36-dropfix.zip` | 709,279 bytes | `42fb5971c9710295494cb8bb659e2d5baf489b1dea834c74147cc8e961ffe36d` |

Signing certificate SHA-256 fingerprint: `ae8a15d51e0bfb7fdf34e4bcb5d7a9d03a8662aad22ca56566779ebca3899feb` (v2 and v3 schemes, one signer).

Commands:
```
# Windows PowerShell
Get-FileHash .\BSRPRO-PM-VAULT-1.0.32-release-signed.apk -Algorithm SHA256
# Linux / macOS
sha256sum BSRPRO-PM-VAULT-1.0.32-release-signed.apk
# Certificate
apksigner verify --print-certs BSRPRO-PM-VAULT-1.0.32-release-signed.apk
```
`apksigner` ships with the Android SDK build-tools. `scripts/release-checksums.sh <file>` prints the hash and the certificate.

- Build instructions: the Android app is built with Gradle; the Android and Password Manager source trees are not public, so no public build recipe exists.
- Independent audit: none published.

## Privacy Shield v9.7.7 release artifact
- Release page: https://github.com/ramhardamp/bsrpro/releases/tag/V9.7.7
- Chrome ZIP: https://github.com/ramhardamp/bsrpro/releases/download/V9.7.7/BSRPRO-Privacy-Shield-v9.7.7-CHROME-STORE.zip
- SHA-256 supplied: `d61cf29f280be50192824e35ae93407c57a56ebd3da27e00747e1f21548cf23f`
- This hash has not been independently recomputed in this environment; verify locally before installing.

## Report a vulnerability
- Email: babasitarampro@gmail.com
- Please do not report vulnerabilities in public issues
- No fixed response or disclosure timeline is promised. A reproducible report with the product and version is answered as soon as possible.
