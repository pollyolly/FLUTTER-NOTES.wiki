### Install Xcode

[Mac App Store](https://itunes.apple.com/us/app/xcode/id497799835)

Agree to Xcode license
```vim
$ sudo xcodebuild -license
```
Install Cocoapods
```vim
$ sudo gem install cocoapods
```
Also Apple Silicon Run the command Below
```
$ sudo gem uninstall ffi && sudo gem install ffi -- --enable-libffi-alloc
```