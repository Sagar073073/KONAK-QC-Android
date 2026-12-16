# KONAK QC Android app

This Android app opens the KONAK QC Google Site in a full-screen WebView.

## Build a downloadable APK using GitHub Actions
1. Create a GitHub repository named `KONAK-QC`.
2. Upload the contents of this folder to the repository (the `.github` folder must be included).
3. Open the repository's **Actions** tab and select **Build KONAK QC APK**.
4. Click **Run workflow**. When the run finishes, open it and download the **KONAK-QC-APK** artifact.
5. Extract the downloaded ZIP. The installable file is `app-debug.apk`.
6. Share that APK with your Android team. On phones, allow installation from the source used to download the APK if Android asks.

## Important
- The APK is a debug build suitable for internal testing/sharing, not a Play Store release.
- The Google Site must be published and accessible to the intended users. If it requires Google sign-in, Google may require sign-in through the browser rather than inside an embedded WebView.
- This workspace does not have the Android SDK/Gradle installed, so it cannot compile the APK here. The included GitHub Actions workflow builds it in GitHub's hosted runner.
