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

In fact, that seems to be fine as it downloads its own SDK uses it. 

#### srcCompat issue
However, ran into an issue, ie:

    [info] QueuedCruncher is using /home/cody/.android/sbt/sdk/build-tools/25.0.0/aapt
    [warn] /home/cody/dev/hello-android-scala/target/android/intermediates/res/layout/main.xml:17:
           error: No resource identifier found for attribute 'srcCompat' 
           in package 'actor.unobservable.test'
    [error] Failed to execute aapt
    [error] (android:rGenerator) Failed to execute aapt
    [error] Total time: 1 s, completed Nov 19, 2016 10:22:54 PM

Tried to use the example `com.example.test test` domain instead of my own and this still had issues.

Tried to workaround this by setting the `xmlns:app` value as described in the [StackOverflow srcCompat workaround post](http://stackoverflow.com/questions/38161864/no-resource-identifier-found-for-attribute-srccompat-in-package-learnapp-andr), but that just led to another.

#### scala 2.11
In order to get another perspective, tried using the Studio to import the project. 

At this point I found out the package is only provided in repos with scala 2.10 compilation (2.10.4 to be exact). I'd rather upgrade to 2.11.8, so I am trying to also compile that way by adding the cross compile option to the build.sbt for sbt-android.

This led to its own interesting errors:

    [error] /home/cody/dev/sbt-android/src/AndroidAppSettings.scala:137: can't expand macros compiled by previous versions of Scala
    [error]     val checkdir = streams.value.cacheDirectory / "proguardRuleCheck"
    [error]                    ^

This seems related to 2.11 not being fully supported for sbt plugins, as sbt 0.13 uses Scala 2.10 for its own work. 

#### explicit add of support appcompat lib
I added this to the root level `build.sbt`:

    libraryDependencies += "com.android.support" % "appcompat-v7" % "25.0.1"

But this led to an `unsupported class file version 52.0` error.

Trying to go for JDK 1.7 first led to issues with plugins, so I removed `.ivy2` and `.sbt` and started over, and got right back to the same point.

```
[error] sbt.IncompatiblePluginsException: Binary incompatibility in plugins detected.
[error] Note that conflicts were resolved for some dependencies:
[error] 	org.scalamacros:quasiquotes_2.10
[error] 	org.bouncycastle:bcpkix-jdk15on
[error] 	org.bouncycastle:bcprov-jdk15on
[error] 	com.google.guava:guava
[error] 	com.android.tools.external.com-intellij:uast
[error] 	com.android.tools:annotations
```

Had to target 1.7 for the final steps. This is what I added to `build.sbt` by the end, on top of the [quickstart instructions](http://scala-android.org/quickstart/):

```
scalaVersion := "2.11.8"

libraryDependencies += "com.android.support" % "appcompat-v7" % "25.0.1"

javacOptions ++= Seq("-source", "1.7", "-target", "1.7")

scalacOptions ++=Seq("-feature", "-Xexperimental" ,"-language:implicitConversions", "-language:postfixOps", "-target:jvm-1.7")
```

#### Android Studio load of hello-android-scala
Started Android Studio, where I already installed the various plugins referenced at [Scala on Android IDE](http://scala-android.org/ide_integration/).

Specified to use the Android SDK v25.

On startup, did see some errors seemingly related to lookup of appcompat-v7, but appearing to mix that with "support-v4"..

```
           [warn]   file:/home/cody/Android/Sdk/extras/google/m2repository/com/android/support/appcompat-v7/25.0.1/appcompat-v7-25.0.1.jar
           [warn] ==== android libraries: tried
           [warn]   file:/home/cody/Android/Sdk/extras/android/m2repository/com/android/support/appcompat-v7/25.0.1/appcompat-v7-25.0.1.jar
           [warn] 	[FAILED     ] com.android.support#support-v4;25.0.1!support-v4.jar:  (0ms)
           [warn] ==== local: tried
           [warn]   /home/cody/.ivy2/local/com.android.support/support-v4/25.0.1/jars/support-v4.jar
```

Also noticed that `TypedViewHolder` was not highlighting properly.


Also corrected the `Manifest file`, `Resources directory` folders to match the `src/main` paths under the `Project Structure/Project Settings/Modules/Android/Structure` menu.

I also tried just running from Intelli-J community edition. Same issues, really. In the end, I opt to run the Nexus 6P with Android API 25 support, and then launch the app from sbt command line. 

I can properly pick up the `TypedViewHolder` in the IDE after I build from sbt command line.

Also able to update the `assets` portion.


## Android VR
- https://github.com/googlevr/gvr-android-sdk
- https://developers.google.com/vr/android/ndk/get-started

Was able to use Android Studio with the Pixel connected via USB to install the ControllerPaint app from the NDK/get-started link above. 

Reminder: don't forget you are plugged into USB when using the headset for this mode :P

Also tried out the Java samples, including making sure a CARDBOARD item would work almost OK on DAYDREAM just by changing the appropriate value in the manifest XML file (although would need to adapt to use the proper controller).

Next goal will be to try Scala for this aspect, which means trying to pull in the VR library and then adapting the current item to a 3D animation.

### Android VR with Scala in Intelli-J

I had to move the set of com.google.vr AARs to a suitable libs folder and include manually in `build.sbt`:
```
localAars ++= Seq(
  file("src/main/libs/base.aar"),
  file("src/main/libs/audio.aar"),
  file("src/main/libs/common.aar"),
  file("src/main/libs/commonwidget.aar"),
  file("src/main/libs/controller.aar"),
  file("src/main/libs/panowidget.aar"),
  file("src/main/libs/videowidget.aar")
)
```

This led to having several dozen unresolved references, ie:
```
Warning: com.google.vrtoolkit.cardboard.proto.nano.Session$TrackerState: can't find referenced class com.google.protobuf.nano.CodedInputByteBufferNano
```

After a bit more changes was able to get a compile including at least one (unused) VR import:

```
resolvers += Resolver.jcenterRepo

localAars ++= Seq(
  file("src/main/libs/base.aar"),
  file("src/main/libs/audio.aar"),
  file("src/main/libs/common.aar"),
  file("src/main/libs/commonwidget.aar"),
  file("src/main/libs/controller.aar"),
  file("src/main/libs/panowidget.aar"),
  file("src/main/libs/videowidget.aar")
)

libraryDependencies ++= Seq(
  "com.android.support" % "appcompat-v7" % "25.0.1",
  "com.google.protobuf.nano" % "protobuf-javanano" % "3.1.0",
  "com.google.android.exoplayer" % "exoplayer" % "r1.5.12"
)

javacOptions ++= Seq("-source", "1.7", "-target", "1.7")

scalacOptions ++=Seq("-feature", "-Xexperimental" ,"-language:implicitConversions", "-language:postfixOps", "-target:jvm-1.7")

proguardOptions ++= Seq(
  "-keepnames class com.google.vr.ndk.** { *; }",
  "-keepnames class com.google.vr.sdk.** { *; }",
  "-keepnames class com.google.vr.vrcore.library.api.** { *; }",
  "-keep class com.google.vr.** { native <methods>; }",
  "-keep class com.google.vr.cardboard.annotations.UsedByNative",
  "-keep @com.google.vr.cardboard.annotations.UsedByNative class *",
  "-keepclassmembers class * {@com.google.vr.cardboard.annotations.UsedByNative *;}",
  "-keep class com.google.vr.cardboard.UsedByNative",
  "-keep @com.google.vr.cardboard.UsedByNative class *",
  "-keepclassmembers class * {@com.google.vr.cardboard.UsedByNative *;}",
  "-keep class com.google.protobuf.nano.*"
)
```

Started down the path of porting the Google VR SDK ControllerClient sample, which has had interesting turns.. also led me to:

[Scala - A better Java for Android](https://robots.thoughtbot.com/scala-a-better-java-for-android)

There are also other projects and talks now worth reviewing:
* [Android my Scala](http://www.slideshare.net/ktoso/android-my-scala-jfokus-2013)
* [Scaloid](https://github.com/pocorall/scaloid)
* [EmptyBrackets](http://emptybrackets.com/)

### Scaloid
Started down the path a bit with Scaloid. It may be more than I need in some regards and not enough in others, but it is a good starting point for how to template around the various "on_" calls from Android, etc.

Need to revisit [my own Scaloid fork](https://github.com/cycle23/scaloid) build where templates are generated, ie: 

[Inside Scaloid](https://github.com/pocorall/scaloid/wiki/Inside-Scaloid)

Tried that out and it just regenerated the same files and reintroduced the unwanted `getVisibileTitleHeight` call. At least with my first attempt at finding the right local `ANDROID_HOME` (ie: `~/.android/sbt/sdk`). For now just moving on with my own hackaround branch of scaloid.

### Scala-ize the Sample

Still working to try and determine best way to scala-ize the sample with the VR toolkit. I'm still just an amateur at the methodology required in Scala, to be honest, but that's exactly what this project is about.



