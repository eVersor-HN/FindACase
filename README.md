# FindACase

File encryption as a single HTML file for Windows and Android. Encrypts files into a standard age vault, no installation. Offline, no account, no telemetry. Proprietary.

Version 1.0.1 · Browser (Windows, Android, Linux, macOS) · Proprietary · paused

## Download

App: https://github.com/eVersor-HN/FindACase/releases/download/v1.0.1/FindACase-1.0.1.html

USB package: https://github.com/eVersor-HN/FindACase/releases/download/v1.0.1/FindACase-1.0.1.zip

1. Download the HTML file, or the package with launchers (`Windows-Start.cmd`, `start.sh`), manual and license files.
2. Verify the hash (see Verify).
3. Copy the file or the unpacked folder to a USB stick or any folder. No installation, no administrator rights.
4. Open `FindACase.html` in a browser, or start a launcher.

## Verify

```
FindACase-1.0.1.html
fad0b489b7cae4aed24667d8cda1970f75c3ebfe2a140242026cb5bf6102e4c7

FindACase-1.0.1.zip
456c20721d523c1a1cceb875092f6fca0f2ffca17f108788ad19b2d43d7e66b4
```

```
Windows: Get-FileHash .\FindACase-1.0.1.html -Algorithm SHA256
Linux:   sha256sum FindACase-1.0.1.html
macOS:   shasum -a 256 FindACase-1.0.1.html
```

The hash must match. Reference: release notes and SHA256SUMS.txt.

The HTML file keeps its hash when renamed. The copy inside the package is named `FindACase.html` and has the same hash.

## Features

### Vault
- All selected files and folders go into one encrypted `.age` file: age v1 with ChaCha20-Poly1305, wrapping a standard tar archive.
- Two locking modes: passphrase (scrypt) or X25519 public key (`age1…`); a public-key vault opens only with the matching private identity.
- Optional key file as second factor in addition to the passphrase.
- Protection level: scrypt work factor 18, 19 or 20 (256 MB, 512 MB or 1 GB RAM to open).
- Truncated or modified vaults are rejected on extraction.
- Verify checks a whole vault without writing files.
- Image and video preview when opening a vault.

### Tools
- Generators for passwords (selectable length, entropy shown), key files and X25519 key pairs.

### Operation
- Streaming with constant memory: a 1 GB vault round-trips at about 115 MB peak memory.
- Launchers start a local server on 127.0.0.1 that serves only the app; this enables direct disk streaming in Chromium browsers.
- German and English interface; tutorial, FAQ and About in the app.

## Requirements

- A current browser. Direct disk streaming on desktop: Chrome, Edge or Brave via launcher. Firefox and Safari use the in-memory path.
- `Windows-Start.cmd`: Windows 10 or 11, built-in PowerShell, no administrator rights.
- `start.sh`: Linux or macOS with PowerShell 7 (`pwsh`) or Python 3.
- Android: open the HTML file directly in the browser; no launcher.

## Privacy

- Network: none. The page sets Content-Security-Policy `default-src 'none'` without `connect-src`; the app cannot open a connection.
- The launchers listen only on 127.0.0.1, serve only `FindACase.html` and check the Host header against DNS rebinding.
- Storage: nothing outside the vaults and files the user saves.
- No account, no telemetry.

## Limitations

- A lost passphrase, key file or private identity cannot be recovered by anyone.
- Opened directly from a file (`file://`), created and extracted files pass through memory; use a launcher for very large vaults on desktop.
- Open vaults only on trusted devices.

## Recovery

The vault format is open. Without FindACase a vault opens with the age command-line tool (or rage) and tar; tar is part of Windows 10 and 11.

```
age -d -o vault.tar vault.age            # passphrase prompt
age -d -i identity.txt -o vault.tar vault.age   # public-key vault
tar xf vault.tar
```

The entry `__tresor_manifest__.json` is the table of contents of the vault.

## License

Proprietary, closed source. Free to use under the terms in LICENSE. Source code is not published.
Third-party components: THIRD_PARTY_NOTICES.md.

Use is free of charge, privately and commercially, including the copies needed to install, back up and deploy it internally. Modification, reverse engineering, sale and redistribution are not permitted, except where mandatory law provides otherwise.

Author and copyright holder: © 2026 Marco Aurelio Fattizzo (eVersor-HN)

Support: Ko-fi ko-fi.com/eversorhn · PayPal paypal.me/FAMarco · Bitcoin bc1qv92c3eyeqvhgfnez7spfd7v2aytkhpshsl65yv
