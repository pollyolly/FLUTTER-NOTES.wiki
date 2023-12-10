## M1
Download Flutter SDK

[Flutter SDK Apple Silicon](https://storage.googleapis.com/flutter_infra_release/releases/stable/macos/flutter_macos_arm64_3.16.3-stable.zip)
or
```vim
$ git clone https://github.com/flutter/flutter.git -b stable
```
Install rosetta and agree to license 
```vim
$sudo softwareupdate --install-rosetta --agree-to-license
```
Create your development folder
```vim
$mkdir dev-flutter
```
Copy the SDK inside the dev-flutter folder
```vim
$unzip ~/Downloads/flutter_macos_3.16.3-stable.zip
$mv flutter_macos_3.16.3-stable dev-flutter
```
#### Add the permanent PATH of your Flutter SDK
Check the shell your are using
```vim
$echo $SHELL

Output: /bin/zsh
```
Edit the Shell if zsh or bash
```vim
$vi $HOME/.bashrc
or
$vim $HOME/.zshrc
```
Add the line below (Path to your SDK)
```vim
# /Users/roco/Desktop/dev-flutter/flutter
export PATH="$PATH:/Users/roco/Desktop/dev-flutter/flutter/bin"
```
Run the command to refresh the PATH
```vim
$source $HOME./zshrc
```
Check the current PATH and Verify flutter command if running
```vim
$ echo $PATH

$ which flutter
```