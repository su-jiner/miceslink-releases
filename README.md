# MiceLink public update channel / 公开更新通道

This repository hosts the signed Windows installer, portable archive and the
machine-readable update manifest for MiceLink 0.0.7.

- Product: MiceLink
- Version: 0.0.7
- Build: 3
- Channel: stable
- Manifest: `https://github.com/su-jiner/miceslink-releases/releases/latest/download/update.json`
- Installer: `https://github.com/su-jiner/miceslink-releases/releases/latest/download/MiceLink_0.0.7_x64-setup.exe`
- Portable: `https://github.com/su-jiner/miceslink-releases/releases/latest/download/MiceLink_0.0.7_portable.zip`
- SHA-256: see `SHA256SUMS.txt`

The application verifies the installer SHA-256 before launching it. The
installer and main executable are signed with the project's code-signing
certificate. Because the certificate is self-signed, Windows SmartScreen may
still warn on machines that have not imported `miceslink-codesign.cer` into
Trusted Root Certification Authorities / Trusted Publishers.

## 0.0.7 build 3 highlights

- AI cursor overlay works on a physical second monitor with mixed DPI.
- In-app update check, download, SHA-256 verification and installer launch.
- Remote crash reporting to the public ntfy topic.
- Keyless public AI chat fallback (Pollinations), local model still preferred.
- Signed NSIS installer and portable ZIP.

## Verify

```powershell
Get-FileHash .\MiceLink_0.0.7_x64-setup.exe -Algorithm SHA256
Get-FileHash .\MiceLink_0.0.7_portable.zip -Algorithm SHA256
```

The expected values are in `SHA256SUMS.txt`. To trust the self-signed
certificate on another Windows machine:

```powershell
Import-Certificate -FilePath .\miceslink-codesign.cer -CertStoreLocation Cert:\CurrentUser\Root
Import-Certificate -FilePath .\miceslink-codesign.cer -CertStoreLocation Cert:\CurrentUser\TrustedPublisher
```
