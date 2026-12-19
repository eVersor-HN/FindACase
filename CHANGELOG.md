# Changelog

## 1.0.1 — 2026-07-05

### Added
- Launcher for Linux and macOS (`start.sh`, PowerShell 7 or Python 3).

### Changed
- The local launcher serves only `FindACase.html` and checks the Host header against DNS rebinding.
- Stricter Content-Security-Policy without `connect-src`.
- Release files, launcher and manual in English; the app stays bilingual (German, English).
- Vault format unchanged; vaults from 1.0.0 open in 1.0.1.

## 1.0.0 — 2026-06-30

### Added
- Encryption of files and folders into one age vault (passphrase with scrypt, or X25519 public key).
- Optional key file as second factor.
- Protection levels: scrypt work factor 18, 19 or 20 (256 MB, 512 MB or 1 GB RAM to open).
- Generators for passwords, key files and X25519 key pairs.
- Verify button that checks a vault without writing files.
- Vault name input on desktop and phone.
- Image and video preview when opening a vault.
- Streaming with constant memory; multi-GB vaults supported.
- Tutorial, FAQ and About in the app; German and English.
- Windows launcher (`Windows-Start.cmd`) for direct disk streaming over localhost.
- SHA-256 checksum published with each release.
