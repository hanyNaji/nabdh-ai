# Nabdh AI (`com.nabdhai.news`) — Android Build & CI/CD Guide

This setup builds an installable Android `.apk` for **Nabdh AI** automatically on GitHub Actions in about 3 minutes—no local Android Studio, Android SDK, or Gradle installation required.

## What's Included

| File | Purpose |
| :--- | :--- |
| `android/app/build.gradle.kts` | Android SDK 35 (`minSdk = 24`), Java 17, core library desugaring, MultiDex, and release signing with automatic debug-key fallback |
| `android/app/src/main/AndroidManifest.xml` | Permissions (`INTERNET`, `ACCESS_NETWORK_STATE`, `RECEIVE_BOOT_COMPLETED`, `WAKE_LOCK`, `POST_NOTIFICATIONS`), RTL (`android:supportsRtl="true"`), and HTTP/HTTPS RSS support |
| `android/app/src/main/res/xml/network_security_config.xml` | Permits cleartext HTTP for legacy RSS feeds while trusting system CAs |
| `android/app/proguard-rules.pro` | Keep rules for Flutter, MultiDex, and HTTP/RSS serialization |
| `.github/workflows/build-apk.yml` | Cloud CI/CD pipeline using [`subosito/flutter-action`](https://github.com/subosito/flutter-action) and Java 17 that auto-scaffolds missing Android files, runs `flutter analyze`, builds the release APK, and uploads it as an Artifact + Release asset |
| `.gitignore` & `android/key.properties.example` | Keeps build outputs, keystores, and API keys out of Git |

---

## 1. Push Your Project to GitHub (No Android Studio Needed)

1. Extract the configuration files into the root folder of your Flutter project (next to `pubspec.yaml` and `lib/`).
2. Create a new empty repository on [GitHub](https://github.com/new) (for example, `nabdh-ai`).
3. Run these commands from your project root:

```bash
git init -b main
git add .
git commit -m "feat: add Nabdh AI Android build config and GitHub Actions APK pipeline"
git remote add origin https://github.com/<YOUR_USERNAME>/<YOUR_REPO>.git
git push -u origin main
```

Every push to `main` automatically starts the **Build Nabdh AI Android APK** workflow.

---

## 2. Download Your Auto-Built `.apk` in ~3 Minutes

### Option A: From GitHub Actions Artifacts (Every Push)
1. Open your repository on GitHub and click the **Actions** tab.
2. Click the latest **Build Nabdh AI Android APK** run (wait ~2–4 minutes for the green checkmark).
3. Scroll down to **Artifacts** and download **`Nabdh-AI-v1.0.<run>.apk`**.
4. Unzip the downloaded archive on your phone or computer and tap the `.apk` to install (enable **Install unknown apps** if prompted by Android).

### Option B: From GitHub Releases (Tagged Versions or Manual Dispatch)
- **Via Git tag:**
  ```bash
  git tag v1.0.0
  git push origin v1.0.0
  ```
- **Via GitHub UI (manual dispatch):** Open **Actions** → **Build Nabdh AI Android APK** → **Run workflow**, keep **Publish a GitHub Release** checked, optionally enter a tag (e.g., `v1.0.0`), and click **Run workflow**.

Once complete, download the `.apk` directly from the **Releases** page on the right sidebar of your repository (powered by [`softprops/action-gh-release`](https://github.com/softprops/action-gh-release)).

---

## 3. Add Your Free Google AI Studio API Key

1. Sign in to [Google AI Studio API Keys](https://aistudio.google.com/apikey) and click **Create API key** (see the [Gemini API key guide](https://aistudio.google.com/docs/api-key) for details).
2. Copy the generated key. **Never commit this key into Git or `lib/`.**
3. Choose how you want to supply the key to Nabdh AI:

### Method A: Inject at Build Time via GitHub Secrets (Recommended for Personal APKs)
1. In your GitHub repo, go to **Settings** → **Secrets and variables** → **Actions** → **New repository secret**.
2. Set **Name** to `GEMINI_API_KEY` and paste your key as the **Secret** value.
3. Re-run the workflow. The pipeline automatically passes `--dart-define=GEMINI_API_KEY=...` to `flutter build apk --release`.
4. Read it in Dart with:
   ```dart
   const geminiApiKey = String.fromEnvironment('GEMINI_API_KEY');
   ```

### Method B: Enter Inside the App (Recommended for Public Releases)
Leave `GEMINI_API_KEY` unset in GitHub Secrets and let users paste their own free Google AI Studio key into the app's **Settings** screen (stored locally on-device with `flutter_secure_storage` or `shared_preferences`).

---

## 4. Optional: Production Release Signing (for Google Play)

Out of the box, `android/app/build.gradle.kts` falls back to debug signing so CI builds work immediately. When you are ready to publish to Google Play (see the [Flutter Android deployment guide](https://docs.flutter.dev/deployment/android)):

1. Generate an upload keystore locally (`keytool -genkey -v -keystore upload-keystore.jks -keyalg RSA -keysize 2048 -validity 10000 -alias upload`).
2. Encode it as Base64: `base64 -w 0 upload-keystore.jks` (Linux) or `base64 -i upload-keystore.jks` (macOS).
3. Add these four repository secrets under **Settings** → **Secrets and variables** → **Actions**:
   - `ANDROID_KEYSTORE_BASE64`
   - `ANDROID_KEYSTORE_PASSWORD`
   - `ANDROID_KEY_ALIAS`
   - `ANDROID_KEY_PASSWORD`

The workflow will automatically detect these secrets and sign your release APK with your production keystore.
