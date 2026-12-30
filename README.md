# APEX CLOULD Launcher — phone APK build

This is the first Android build: APEX email/password sign-in, Supabase role lookup, role-based Owner/Admin vs User screens, and sign-out. It is not yet a working Minecraft launcher. Microsoft/Xbox/Minecraft authentication, account ownership checks, downloading Minecraft assets/libraries, runtime setup, mods, touch controls, and actual game launching are not implemented. Admin dashboard sections are previews only.

## Build using only an Android phone
1. Create/sign in to a GitHub account in your phone browser or GitHub app.
2. Create a **new private repository** named `apex-clould-launcher`.
3. Upload the contents of this ZIP into the repository (not the ZIP file itself). Keep the `.github/workflows/build-apk.yml` path.
4. Open the repository's **Actions** tab. If prompted, enable workflows.
5. Open **Build APEX CLOULD APK** and tap **Run workflow** (or wait for the push build).
6. Wait for the green successful run. Open that run, scroll to **Artifacts**, and download `APEX-CLOULD-Launcher-debug-apk`.
7. Extract the downloaded artifact ZIP and tap `app-debug.apk` to install. Android may ask you to allow installs from that browser/files app.

The project currently contains the Supabase project URL and publishable key supplied for this launcher. A publishable key is intended for client use; access must still be protected by correct Supabase Row Level Security. Never put a Supabase service-role key in this app.

## Build locally
Open this folder in Android Studio, use JDK 17, then run `gradle assembleDebug` (or the Gradle wrapper if you add one).
