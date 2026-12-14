# Rider's Keep (Private Source Repository)

Private Capacitor Android project and source code for **Rider's Keep** (`com.riders.keep`).

## Project Structure
- `www/index.html` — Main single-file application (UI, i18n, calculator, monthly tracker, order & net pay, notepad, Google Drive sync, auto-update checker).
- `capacitor.config.json` — Capacitor app configuration (`com.riders.keep`).
- `package.json` — Capacitor & Android plugins (`GoogleAuth`, `Filesystem`, `Share`, `App`, `BiometricAuthNative`).
- `riders-keep.keystore` — Fixed release signing keystore.
- `.github/workflows/build-apk.yml` — Automated GitHub Actions workflow that builds and signs `Riders-Keep.apk`.

## How to Build & Release an Update
1. Open `www/index.html` and increment `const APP_VERSION = "1.0.0";` (e.g., to `"1.0.1"` or `"1.1.0"`).
2. Commit and push the changes to `main`.
3. Go to the **Actions** tab and download the generated `Riders-Keep.apk` artifact.
4. Upload the new `Riders-Keep.apk` as a Release (with matching tag, e.g., `v1.1.0`) to the public `maruf072/riders-keep-updates` repository, and update `version.json` there if needed.
