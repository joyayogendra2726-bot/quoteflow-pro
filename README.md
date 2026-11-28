# QuoteFlow Pro (Capacitor 7 + GitHub Actions)

## Quick Play Store Build Steps
1. Create a new repository on GitHub (e.g., `quoteflow-pro`).
2. Upload all files from this ZIP (`www/index.html`, `package.json`, `capacitor.config.json`, `.github/workflows/android-build.yml`).
3. Go to **Actions** tab on GitHub to download your compiled APK for testing on Android.
4. For Play Store release, add your keystore secrets and run `./gradlew bundleRelease` to generate the `.aab` file.
