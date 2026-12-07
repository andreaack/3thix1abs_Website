# EthixLabs download site

Static site (no build step). Deploy to Vercel as-is.

## Before deploying
1. Put your APK at `downloads/EthixLabs.apk` (or change `CONFIG.apk` in `index.html`).
2. Edit the `CONFIG` block near the bottom of `index.html`: version, size, Android version, SHA-256, demo video link.
3. The supplied logo, VulnBot art, four character portraits, and animated demo are in `images/` and are displayed on the site.
4. Replace `[add names]` in the footer with the proponents.

## Deploy
- Vercel dashboard: New Project, then drag this folder in (or import from GitHub). Framework preset: Other. No build command; output directory is the root.
- Or CLI: `npm i -g vercel`, then `vercel --prod` inside this folder.

## Notes
- Vercel static files must be under 100 MB each, which is enough for most Flutter APKs.
- Build a smaller APK with `flutter build apk --split-per-abi` if needed.
- Get a checksum with `sha256sum EthixLabs.apk`.
- Replace or update the images in `images/` to change the logo, character art, or demo shown on the site.
