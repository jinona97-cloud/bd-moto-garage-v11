# BD Moto Garage 3D v11

Android motorcycle garage and riding game. The interface and 3D scene are bundled
locally in the Android app, so the game does not need a web server to run.

## Build

Open this directory in Android Studio, or build from a machine with JDK 17,
Gradle 8.7, and Android SDK 34 installed:

```sh
gradle assembleDebug
```

The installable debug APK is written to
`app/build/outputs/apk/debug/app-debug.apk`. To install it on a connected device:

```sh
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

GitHub Actions also builds the debug APK on every push. Download it from the
**apk** artifact on the workflow run page.
