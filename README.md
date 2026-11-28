# Tim Android downloads

Public download page for the signed Tim Android app. The private Tim source stays in `CoffeeHouse-Systems/Tim`.

GitHub Pages publishes `docs/` on `main`. The page serves `docs/Tim-Android.apk` directly. Each new Android release should use the same package ID and signing key, increment `android.versionCode`, replace that APK, and update the version text in `docs/index.html`. A GitHub Release can also archive each build, but the Pages APK is the verified download path.
