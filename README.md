# EMI Calc — Android WebView APK Builder

This project wraps `https://tvsdo.github.io/calculator/` in a native Android WebView and uses **GitHub Actions** to build the APK automatically.

## How to Build Your APK on GitHub
1. Extract this `.zip` file.
2. Create a new repository on GitHub (e.g., `emi-calc-apk`).
3. Upload all the extracted files and folders (make sure `.github/workflows/build-apk.yml` is included).
4. Go to the **Actions** tab in your repository.
5. Click **Build Android APK** → **Run workflow** (or wait for the automatic push build).
6. Once the build shows a green checkmark, click the run, scroll to **Artifacts**, and download **EMI-Calc-APK**.
7. Extract the downloaded artifact to get `app-debug.apk` and install it on your Android phone.
