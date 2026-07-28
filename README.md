# Background runner postinstall issue with Capacitor 9

Installing the Capacitor 9 compatible version of Background Runner plugin (currently a dev version as there's no alpha yet) in an existing Capacitor 9 Android app makes the Android build fail with 

```java
Could not compile build file '(...)/android/app/build.gradle'.
> startup failed:
  build file '(...)/android/app/build.gradle': 5: The LHS of an assignment should be a variable or a field accessing expression @ line 5, column 81.
     unner/android/src/main/libs', 'libs' = "
```

The reason for this is the background-runner postinstall script https://github.com/ionic-team/capacitor-background-runner/blob/680817f05de1ed21aa9c539387ae27877c936654/packages/capacitor-plugin/scripts/install_libs.js#L25 that expects to add a line below the `capacitor-cordova-android-plugins` line, but with Capacitor 9 that line only exists if the app has Cordova Plugins. This app doesn't, so the line gets added in the wrong place and causes the build to fail.

## Created with Capacitor Create App

This app was created using [`@capacitor/create-app`](https://github.com/ionic-team/create-capacitor-app),
and comes with a very minimal shell for building an app.

### Running this example

To run the provided example, you can use `npm start` command.

```bash
npm start
```
