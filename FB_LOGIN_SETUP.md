# Facebook Login + APK Build (GitHub Actions)

Aapne bola tha FB login add karke APK GitHub Action par banana hai.

## Current issue

Is repository me abhi Android app ka source code nahi hai. Sirf `ONLY.zip` me `libbgmi.so` binary file hai.
Isliye direct FB Login code add karna possible nahi hai jab tak Java/Kotlin Android source files na mil jayein.

## Maine kya add kiya

- `.github/workflows/android-apk.yml` add kiya hai.
- Ye workflow Android source available hone par `assembleDebug` run karke APK artifact upload karega.
- Agar source missing hoga (`gradlew` / `settings.gradle`), workflow clear error dega.

## FB Login add karne ke liye aapko kya dena hoga

Please repo me ye files/folders push karo:

- `app/` module source
- `build.gradle` / `settings.gradle`
- `gradlew` + `gradle/wrapper/*`
- AndroidManifest + login screen code

Uske baad main:

1. Facebook SDK dependency add kar dunga.
2. `AndroidManifest.xml` me internet + fb metadata/config set karunga.
3. Login activity/fragment me FB login flow integrate karunga.
4. Workflow me release/debug APK output refine karunga.

