# Build APK from a Huawei tablet using GitHub

This project includes a GitHub Actions workflow at `.github/workflows/android-apk.yml`.
GitHub builds the Android APK in the cloud; the tablet only needs a browser.

## Steps

1. Sign in to GitHub and create a **new repository**. A private repository is fine.
2. In the repository, choose **Add file → Upload files**.
3. Extract this ZIP first, then upload the *contents* of the `blender-apk-mobile` folder
   (including the hidden `.github` folder) to the repository's `main` branch.
   If the GitHub mobile website hides `.github`, switch the browser to Desktop site.
4. Open the repository's **Actions** tab. If GitHub asks to enable workflows, allow it.
5. Select **Build Android APK**, then tap **Run workflow**. A push to `main` also starts a build.
6. Wait until the run has a green check. Open that run, scroll to **Artifacts**, and download
   `blender-apk-mobile-release`.
7. Extract the downloaded artifact ZIP. It contains `app-release.apk`.

## Important

- This creates an APK build artifact; it does not publish the app on Google Play.
- The current app is a starter/demo project. Login registration, a production MCP client,
  and a real text-to-3D generation service are not fully implemented yet.
- The APK may need a reachable backend URL to use backend features. Building the APK alone
  does not deploy the backend.
- GitHub may require a verified account or additional security checks to run Actions.
