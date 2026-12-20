# ShiftEqua for Windows

ShiftEqua is the new name for ShiftCare. Current published beta: **ShiftEqua 0.22.4-beta** (`v0.22.4-beta`), 2026-12-20, an unsigned preview build.

- [Download the Windows installer](https://github.com/LittleDespairs/ShiftEqua-Releases/releases/download/v0.22.4-beta/ShiftEqua_Setup_0.22.4-beta.exe)
- [Release notes and SHA-256](https://github.com/LittleDespairs/ShiftEqua-Releases/releases/tag/v0.22.4-beta)
- [Demo release](https://github.com/LittleDespairs/ShiftEqua-Demo-Beta/releases/tag/v0.22.4-beta)
- [Normal and Demo downloads](https://download.shiftcare.co.il/)
- [Employee portal](https://portal.shiftcare.co.il/login)

On first launch, select **Add organization** and confirm the owner email to create the cloud organization and synchronize it with this computer. Existing local organizations can connect from the personal account page. Existing cloud users can sign in directly.

The download page detects published installers from GitHub Releases. It accepts both `ShiftEqua_Setup_*` / `ShiftEqua_Demo_Setup_*` and the historical `ShiftCare_*` filenames, preferring the ShiftEqua filename when both represent the same version. The standard API uses `LittleDespairs/ShiftEqua-Releases`, with `LittleDespairs/Schedule_app_releases` as a transition fallback. The Demo API uses `LittleDespairs/ShiftEqua-Demo-Beta`, with `LittleDespairs/ShiftCare-Demo-Beta` as a fallback. The repositories have been renamed; switching the Pages custom domain remains a separate deployment step.

This repository distributes Windows installers and release metadata. Current application source code is maintained in a private repository and is not included in this release snapshot. Historical commits and releases are preserved.

The 0.22.4-beta installers are **not Authenticode-signed** and are installed manually. Back up your local database and close the application before updating. The `ShiftCare_*` files attached to the 0.22.4-beta releases are byte-identical compatibility aliases for older update clients.

Clients through 0.22.3 may require one manual installation of this update. New builds verify update installers against SHA-256 metadata from the official GitHub release channel; a configured publisher certificate remains mandatory when present. New commercial offline activation still requires the approved license issuer public key. Existing cloud legacy entitlements and trials remain supported.

Version 0.22.0 updates branding, installer filenames, icons and public repository names while preserving installation identities, data locations and license formats. Publishing Windows installers and deploying the cloud backend are separate operations; the Windows version alone does not establish the running portal's version.

The historical [0.21.5 release notes](RELEASE_0.21.5.md) and existing release assets retain their original ShiftCare names and recorded checksums.

Android development is deferred and no Android package is included in this release.
