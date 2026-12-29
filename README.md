# ShiftEqua for Windows

ShiftEqua is the new name for ShiftCare. The current minor update is **ShiftEqua 0.23.3-beta** (`v0.23.3-beta`), 2026-12-29, an unsigned preview build.

- [Download the Windows installer](https://github.com/LittleDespairs/ShiftEqua-Releases/releases/download/v0.23.3-beta/ShiftEqua_Setup_0.23.3-beta.exe)
- [Release notes and SHA-256](https://github.com/LittleDespairs/ShiftEqua-Releases/releases/tag/v0.23.3-beta)
- [Demo release](https://github.com/LittleDespairs/ShiftEqua-Demo-Beta/releases/tag/v0.23.3-beta)
- [Normal and Demo downloads](https://download.shiftequa.co.il/)
- [Employee portal](https://portal.shiftequa.co.il/login)

Sign in as an owner or administrator to receive the update prompt. If the first check fails, the app tries again when you reconnect. The generator keeps absences in the schedule history and looks for replacements. The final summary reports staffing gaps down to the minute and checks minimum numbers of women and men after balancing. Select **Forgot password?** at sign-in to request an email link. Local accounts need a mail service and a recovery URL for the local installation.

Try assigning a shift on the weekly overview. You can also select a schedule cell to choose a shift or change its hours. Select **Take a tour** beside the page title to practice again.

On first launch, select **Add organization** and confirm the owner email to create the cloud organization and synchronize it with this computer. Existing local organizations can connect from the personal account page. Existing cloud users can sign in directly.

**Add organization** remains available after the first company is configured. Each additional company opens in a separate window with its own local database, cloud synchronization settings and saved sign-in session. Use the saved organization list on the sign-in screen to reopen a company, or **Personal account → Add or open organization** to return to that screen. If your cloud account belongs to several eligible organizations, select the company when signing in. Loading another organization does not replace the first company's local data.

The download page detects published installers from GitHub Releases. It accepts both `ShiftEqua_Setup_*` / `ShiftEqua_Demo_Setup_*` and the historical `ShiftCare_*` filenames, preferring the ShiftEqua filename when both represent the same version. The standard API uses `LittleDespairs/ShiftEqua-Releases`, with `LittleDespairs/Schedule_app_releases` as a transition fallback. The Demo API uses `LittleDespairs/ShiftEqua-Demo-Beta`, with `LittleDespairs/ShiftCare-Demo-Beta` as a fallback.

Use Feedback to report a problem or request a feature. The administration inbox receives reports directly. If the cloud is unavailable, keep the app open after reconnecting the same account and organization so queued reports can be delivered.

This repository distributes Windows installers and release metadata. Current application source code is maintained in a private repository and is not included in this release snapshot. Historical commits and releases are preserved.

The 0.23.3-beta installers are **not Authenticode-signed**. Back up your local database before updating. For a manual update, close the application and run the downloaded installer. The `ShiftCare_*` files attached to the 0.23.3-beta releases are byte-identical compatibility aliases for older update clients.

Clients through 0.22.3 may require one manual installation of this update. Current builds can install an unsigned update after verifying its size and SHA-256 against fresh metadata from the official GitHub release channel. Absence of a publisher certificate alone does not disable this path. If a certificate pin is configured in the client, a valid signature from that certificate is also mandatory. The update dialog reports the reason if the release cannot be verified. New commercial offline activation still requires the approved license issuer public key. Existing cloud legacy entitlements and trials remain supported.

Version 0.22.0 updates branding, installer filenames, icons and public repository names while preserving installation identities, data locations and license formats. Publishing Windows installers and deploying the cloud backend are separate operations; the Windows version alone does not establish the running portal's version.

The historical [0.21.5 release notes](RELEASE_0.21.5.md) and existing release assets retain their original ShiftCare names and recorded checksums.

Android development is deferred and no Android package is included in this release.
