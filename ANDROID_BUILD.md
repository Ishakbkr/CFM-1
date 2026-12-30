# TOUCHLINE 27 — Android build

The repository now has an ARM64 Android native-extension target for the Godot 4.7 GDExtension API.

## Run the free build

Open the repository's **Actions** tab, select **Android ARM64 native extension**, then choose **Run workflow**. The workflow installs SCons and Android NDK 27.2.12479018, builds the C++ extension, and uploads `libfootball.android.template_release.arm64.so` as an artifact.

## Scope and limitations

This workflow builds the native C++ GDExtension only. It does **not** create a complete APK. A complete Android release still needs a compatible Godot 4.7 Android export template, a successful project import/export, and testing on an Android device. A failed workflow is a build diagnostic, not a usable game build.

The existing Windows library mappings remain in place. The Android mapping is in `demo/bin/football.gdextension`.
