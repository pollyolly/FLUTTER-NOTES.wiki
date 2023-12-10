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
### Troubleshoot
```
ERROR:  Error installing cocoapods:
	The last version of drb (>= 0) to support your Ruby & RubyGems was 2.0.5. Try installing it with `gem install drb -v 2.0.5` and then running the current command again
	drb requires Ruby version >= 2.7.0. The current ruby version is 2.6.10.210.
```
```
$ sudo gem install drb -v 2.0.5
```