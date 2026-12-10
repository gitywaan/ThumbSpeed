# ThumbSpeed phone-only GitHub build

1. Create a **public** GitHub repository named `ThumbSpeed`.
2. On the repository page choose **Add file → Upload files**.
3. Upload the contents of this folder (including the hidden `.github` folder and its workflow file).
4. Commit the upload to the `main` branch.
5. Open the repository's **Actions** tab. Select **Build ThumbSpeed APK**, then **Run workflow** if it has not started automatically.
6. Open the completed workflow run, scroll to **Artifacts**, and download `ThumbSpeed-debug-APK`.
7. Extract the downloaded ZIP on your phone and install `app-debug.apk`. If Android asks, allow installs from your browser or file manager.

The APK is a debug build for testing. This project is designed to work offline.
