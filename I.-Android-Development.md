# Android Development

## Android Setup
- [Android Studio](https://developer.android.com/studio/index.html)
- [Scala NDK (native dev kit)](http://developer.android.com/ndk/downloads/index.html)

Android Studio is Intelli-J based. Installed "scala" and "android-scala" plugins.

Installed some OS level stuff (not sure if needed):

    root@madamDrip:~/dev# apt install android
    root@madamDrip:~/dev# apt install androidsdk*     

## Android Scala Setup
First scanned through these but did not want to start with activator and not ready to optimize emulator, but may be useful later.
- [Macroid - ScalaOnAndroid](http://macroid.github.io/ScalaOnAndroid.html)
- [47 Degrees - Scala on Android](http://www.47deg.com/blog/scala-on-android-preparing-the-environment)
- [Scala Libs for Android Emulator](https://github.com/svenwiegand/scala-libs-for-android-emulator)

### Scala Android
- [Scala-Android github](https://github.com/scala-android)
- [Scala-Android Quickstart](http://scala-android.org/quickstart/)

This is a tutorial that starts from command line and assumes SDK installed directly. Android Studio is now the main method to get to the SDK.. I did download the NDK directly. Not sure if this is going to be an issue yet or not, but will proceed.

In fact, that seems to be fine as it downloads its own SDK uses it. However, ran into an issue, ie:

    [info] QueuedCruncher is using /home/cody/.android/sbt/sdk/build-tools/25.0.0/aapt
    [warn] /home/cody/dev/hello-android-scala/target/android/intermediates/res/layout/main.xml:17:
           error: No resource identifier found for attribute 'srcCompat' 
           in package 'actor.unobservable.test'
    [error] Failed to execute aapt
    [error] (android:rGenerator) Failed to execute aapt
    [error] Total time: 1 s, completed Nov 19, 2016 10:22:54 PM


## Android VR
https://github.com/googlevr/gvr-android-sdk
https://developers.google.com/vr/android/ndk/get-started

