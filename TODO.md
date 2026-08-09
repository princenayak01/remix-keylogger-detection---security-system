# Build & Rebuild Task Plan

## Steps

- [x] 1. Download & install Gradle 9.2.0 to C:\Gradle
- [x] 2. Download Android SDK command-line tools to C:\Android\Sdk
- [x] 3. Install SDK packages: platform-tools, platforms;android-36, build-tools;36.1.0
- [x] 4. Accept Android SDK licenses
- [x] 5. Create local.properties with sdk.dir
- [x] 6. Generate debug.keystore at project root
- [x] 7. Fix JVM Out-of-Memory crashes: reduce Gradle heap (-Xmx4g -> -Xmx1536m), cap metaspace, reduce workers, disable parallel & configuration cache in gradle.properties
- [x] 8. Run `gradle :app:assembleDebug` and fix any build errors
- [x] 9. Run unit tests `gradle :app:testDebugUnitTest`
- [x] 10. Verify APK output

