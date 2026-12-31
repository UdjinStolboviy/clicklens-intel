# Clicklens intel

Signed threat database packs for the [Clicklens](https://play.google.com/store/apps/details?id=com.do1ob.clicklens) app.

The files are in the [`clicklens-intel` release](https://github.com/UdjinStolboviy/clicklens-intel/releases/tag/clicklens-intel) and are replaced automatically:

- `manifest.json`: version, build time, SHA-256 and Ed25519 signature of the current pack
- `intel-<version>.bin`: truncated SHA-256 hashes of known phishing addresses, no readable addresses

The app downloads the same files for everyone and accepts a pack only if its signature is valid.

## Source

[Phishing.Database](https://github.com/Phishing-Database/Phishing.Database), MIT License, Copyright (c) its authors. The license text is in [LICENSE-Phishing.Database](LICENSE-Phishing.Database).
