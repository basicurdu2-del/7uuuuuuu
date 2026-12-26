# Hermit APK Builder

Build your own [Hermit](https://hermit.chimbori.com/) Lite App APK right from GitHub — no Android Studio required.

## How It Works

This repo contains a template Android project. A GitHub Actions workflow takes your inputs (app name, URL, package ID, logo), patches the template, builds a debug APK, and uploads it as an artifact you can download.

## Usage

1. [Fork this repository](https://github.com/flameshikari/hermit-lite-app-example/fork) or use it as a template.

2. Go to **Actions** > **Build APK** > **Run workflow**.

3. Fill in the inputs:

   | Input | Description | Example |
   |---|---|---|
   | **App Name** | Name shown in the app drawer | `Wikipedia` |
   | **App URL** | URL Hermit will open | `https://en.m.wikipedia.org/` |
   | **App ID** | Unique Android package name | `pw.hexed.hermit.wikipedia` |
   | **Logo URL** | Direct link to a PNG icon | `https://example.com/icon.png` |

4. Click **Run workflow** and wait for the build to finish.

5. Once complete, open the finished workflow run, scroll to **Artifacts**, and download the APK.

6. Transfer the APK to your Android device and install it.

## Notes

- The logo should be a 512x512 PNG image.
- The App ID must be unique per app. Use reverse domain notation (e.g. `com.example.myapp`).
- The APK is a debug build — it can be installed directly without signing.
- **Do not publish these APKs on Google Play.** They are meant for personal use only.
