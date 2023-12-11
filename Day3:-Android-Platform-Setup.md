Install Android

[Android Studio](https://developer.android.com/studio)

Accept Android Studio License
```vim
$ flutter doctor --android-licenses
```
### Install Android SDK Command-line Tools
```
1. Open Android
2. Go To "SDK Manager"
3. Click "SDK Tools" Tab
4. In the list check "Android SDK Command-line Tools"
```

### Troubleshoot
```
cmdline-tools component is missing
      Run `path/to/sdkmanager --install "cmdline-tools;latest"`
      See https://developer.android.com/studio/command-line for more details.
```
```
/Users/roco/Library/Android/sdk --install "cmdline-tools;latest"
```
```
Android license status unknown.
      Run `flutter doctor --android-licenses` to accept the SDK licenses.
      See https://flutter.dev/docs/get-started/install/macos#android-setup for more details.
```
```
$ flutter doctor --android-licenses
```