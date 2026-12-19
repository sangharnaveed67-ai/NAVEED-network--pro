# Naveed Network Pro

A starter Android app for checking mobile signal level, mobile data network type (including 4G LTE / 5G NR where exposed by the phone), and approximate download speed.

## Build with Android Studio
1. Install Android Studio on a computer.
2. Open this folder as an existing project.
3. Let Android Studio download the Android Gradle Plugin and dependencies.
4. Connect an Android phone, enable USB debugging, and press Run; or choose **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. On first launch, allow the Phone permission for signal monitoring.

## Important limitations
- This app reads signal information exposed by Android. Some phone makers/carriers restrict or report incomplete signal/network details.
- The app cannot increase Zong coverage, force a 5G connection, or make a weak signal stronger.
- 5G appears only if the SIM, phone, plan, location and carrier network support it.
- The speed test downloads about 5 MB from Cloudflare; mobile data charges may apply.
- This is source code, not a compiled APK. It has not been built or tested on a physical phone in this environment.
