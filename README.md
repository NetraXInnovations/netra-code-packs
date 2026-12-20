# Netra Code packs

The download that finishes installing **Netra Code**, the blind-first code editor for Android.

Netra Code installs small, under 50 MB. The heavy parts, such as the Kotlin and Java compilers, the Android build tools and the libraries they need, come from this repository the first time you open the app. You download them once, and after that Netra Code works fully offline.

## For people using Netra Code

You don't need to do anything here. On first open, Netra Code shows **Set up Netra Code** with a **Download now** button. Tap it and wait for it to finish.

- **Size:** shown on the setup screen before you start. Wi-Fi is best.
- **Stopped halfway?** Tap **Try again**. The download continues where it stopped; it does not start over.
- **Screen readers:** the setup screen works with TalkBack and reads the progress aloud every 10 percent.
- **Privacy:** the download is a plain file from GitHub. Netra Code sends nothing about you or your code.

## What is in a pack

Each release holds one file, `netra-pack.zip`, built together with one exact version of the app:

| Part | What it does |
|---|---|
| App code | The editor, compilers and build system that the small install loads |
| Build tools | `android.jar`, R8 and the Kotlin compiler's resources |
| Libraries | Room, Hilt, Moshi and Glide support, and the search index |

## Safety

The app only loads a pack it can verify. Every Netra Code build carries the **SHA-256 checksum** of its own pack. After the download, the app checks the file against it. A damaged or changed file is deleted and never loaded.

A pack works only with the app version it was built with. The release tag (for example `v3.58.1`) matches the app's version name.

## For maintainers: publishing a pack

1. Build the small APK and its pack:

   ```powershell
   .\gradlew :ide-android:netraSplitRelease
   ```

   This writes two files to `app/ide-android/build/outputs/netra/release/`:
   - `netra-code-lite.apk`, the small app you give to users
   - `netra-pack.zip`, the file to upload here

2. In this repository, open **Releases**, then **Draft a new release**.
3. Create the tag `v` + the app's version name, for example `v3.58.1`. The build log prints the exact tag.
4. Attach `netra-pack.zip`. Keep that exact file name.
5. Publish the release, then share `netra-code-lite.apk`.

Upload the pack from the **same build** as the APK. A pack from any other build fails the checksum check, and the app asks the user to try again.

## License

The packs contain Netra Code and the open-source tools it is built on. Each tool keeps its own license.
