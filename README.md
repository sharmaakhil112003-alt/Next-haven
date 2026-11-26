# Nest Haven

Nest Haven is an Android room rental application built with Kotlin, Jetpack Compose, Material Design 3, Firebase Authentication (Email/Password), and Cloud Firestore.

## Project Configuration

- **App Name:** Nest Haven
- **Package / Namespace:** `com.example`
- **Application ID:** `com.aistudio.nesthaven.vktmrx`
- **Firebase Project:** `gen-lang-client-0181466425` (`app/google-services.json`)

## Building the Debug APK

### Option 1: GitHub Actions (No Computer Required)

1. Export/push this project to your GitHub repository.
2. Open your repository on GitHub and tap the **Actions** tab.
3. Select **Build Nest Haven Debug APK** (runs automatically on push to `main`/`master`, or tap **Run workflow**).
4. Once complete, download the **`nest-haven-debug-apk`** artifact and extract `app-debug.apk`.

### Option 2: Command Line (Android Studio / Terminal)

Before building on a fresh clone where `debug.keystore` is not present:

```bash
base64 -d debug.keystore.base64 > debug.keystore
cp .env.example .env
chmod +x gradlew
./gradlew :app:assembleDebug
```

The generated debug APK will be located at:

```text
app/build/outputs/apk/debug/app-debug.apk
```
