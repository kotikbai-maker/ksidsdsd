# KisChat iOS build project

This is a Tauri 2 iOS wrapper for the live KisChat web messenger at https://kischat.netlify.app/.
It does **not** contain the messenger's server or frontend source code; the app opens the hosted service.

## Build in Codemagic

1. Upload this entire ZIP to a GitHub repository (extract it first; do not upload only individual files).
2. In Codemagic, add the GitHub repository and select `codemagic.yaml` workflow `kischat-ios`.
3. Run the build. Codemagic uses a macOS machine with Xcode to generate the iOS project and build the IPA.
4. For a device-installable development IPA, Apple signing/provisioning may be required. For App Store distribution, configure Apple Developer signing and change the build command to `npm run ios:appstore`.

## Important

- The app requires internet access because the messenger is hosted on Netlify.
- This wrapper does not add native push notifications or offline messaging.
- The bundle identifier is `app.kischat.messenger`; change it before publishing if needed.
- Never put Apple private keys, passwords, or Supabase service-role keys in this repository.
