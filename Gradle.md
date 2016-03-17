Gradle
===
Multiple dex exception on Android 4.4 devices.
After I create the module of GCM, the logcat will throw the exception.
* Step 1. Add one line in dependency `compile 'com.android.support:multidex:1.0.0'` in gradle.
* Step 2. Add `android:name="android.support.multidex.MultiDexApplication"` in <application> tag in `AndroidMainfest.xml`


