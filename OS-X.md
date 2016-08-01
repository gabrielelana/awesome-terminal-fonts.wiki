## Install Fonts

Install the fonts from the `./build` directory by double-clicking them in Finder.app:

- `devicons-regular.ttf`
- `fontawesome-regular.ttf`
- `octicons-regular.ttf`
- `pomicons-regular.ttf`

![image](https://cloud.githubusercontent.com/assets/990216/17275509/926c3238-56d0-11e6-9c2e-5e1e8e55e2d8.png)

You can organize them in a collection:

![image](https://cloud.githubusercontent.com/assets/990216/17275518/d954bb16-56d0-11e6-9a1d-a7d89b86ae1a.png)

## Disable System Integrity Protection

Reboot your mac and hold <kbd>CMD+R</kbd> after the startup chime.

Launch Terminal.app from the Utilities menu once booted into System Recovery and run:

```
csrutil disable; reboot
```

## Edit Plist

Once rebooted back into normal mode,  use Xcode.app to open and edit the plist file after first copying it to `~/Desktop`:

```
cp /System/Library/Frameworks/ApplicationServices.framework/Frameworks/CoreText.framework/Resources/DefaultFontFallbacks.plist ~/Desktop
```
```
open -a Xcode.app ~/Desktop/DefaultFontFallbacks.plist
```
In the plist editor, expand "monospace" then click the <kbd>+</kbd> icon to add a new row and type in `Pomodoro`. Do this three more times for `FontAwesome`, `Octicons`, and `Icomoon` until the plist looks like:

![image](https://cloud.githubusercontent.com/assets/990216/17275438/b7e8351e-56cd-11e6-9222-f18322b74aef.png)

## Overwrite `DefaultFontFallbacks.plist`

Make a backup of the original `DefaultFontFallbacks.plist`:

```
cp /System/Library/Frameworks/ApplicationServices.framework/Frameworks/CoreText.framework/Resources/DefaultFontFallbacks.plist ~/DefaultFontFallbacks.plist.bak
```

Close Xcode.app and move the file back into place, overwriting the original:

```
sudo mv ~/Desktop/DefaultFontFallbacks.plist /System/Library/Frameworks/ApplicationServices.framework/Frameworks/CoreText.framework/Resources/DefaultFontFallbacks.plist
```

## Re-Enable System Integrity Protection

Now reboot into recovery mode again (<kbd>CMD+R</kbd>) and re-enable System Integrity Protection:

```
csrutil enable; reboot
```

Tested with iTerm2 Build 3.0.5