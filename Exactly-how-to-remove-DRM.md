## Preparing

DeDRM doesn't work on books from or for a Kindle Fire. nor on Kindle books from Android or iOS.

It does work on books for an E-ink Kindle, and books for older versions of Kindle for PC or Mac.

#### 1: Use Kindle for PC 1.26 or earlier.

TODO: The instructions here should possible be merged with those from this forum post:
https://www.mobileread.com/forums/showthread.php?t=283371

> Version `1.26` Exe Archive:  https://keybase.pub/koumaza/Archive/kindle-for-pc-1-26-55076.exe

> However, 1.26 < 1.24, it may not work well with ___`Kindle Unlimited`___.
> It is likely to work below 1.24.
> (The 1.24 download link is dead. You can use 1.17 instead.)
>> Version `1.17` Exe Archive: https://keybase.pub/koumaza/Archive/kindle-for-pc-1-17-44183.exe

#### 2: Use Calibre 
> https://download.calibre-ebook.com/ `version` /calibre-64bit- `version` .msi<br>(E.g. ___`4.x.x`___ [5.x.x are currently not supported.])

On Mac or PC, Calibre with DeDRM needs to be installed on the same machine and user as Kindle for Mac or PC. Then DeDRM can automatically retrieve the Kindle's key.

#### 3: Install DeDRM Plugin
1. Download Latest Release From: [`apprenticeharper` / `DeDRM_tools` / __`releases`__](https://github.com/apprenticeharper/DeDRM_tools/releases)
   > (E.g. DeDRM_tools_`version`.zip)

2. Extract the above zip to find `DeDRM_Plugin.zip`
3. Install
   1. Open Calibre
   2. `Preferences` > `Plugins` > `Load plugin from file` (Chose `DeDRM_Plugin.zip`)
4. Configure (For Calibre on Linux only)
   * If you are running Calibre on Linux, you'll have to add the Kindle for PC serial number to DeDRM, by running the kindlekey.py script. (TODO, detail or link to exactly how to do this.)

## Remove DRM
#### 1. Launch the installed desktop Kindle and login.
#### 2. Download the book for which you want to remove DRM. (Use Right-Click)
> It will be downloaded to `C:\Users\username\Documents\My Kindle Content\***\***.azw`
>> Replace *** in your case.
#### 3. Import the book into Calibre
> Use any of the methods in the UI, Drag-and-Drop, or the Import Wizard, etc..
> DRM is removed when importing books to Calibre, not when converting to other formats.
#### 4. This is the end of the procedure. Good job on your hard work.

## Troubleshooting
Some common problems users are reporting, with explanations, fixes or workarounds.
TODO: Make it easy for users to find an entry by looking for the symptom they will be observing.

1. Trying to install DeDRM 6.8.0 on Calibre 5. This does not work, please downgrade Calibre to the latest 4.x version.
1. Trying to install the whole DeDRM zipfile, instead of the plugin zipfile (can we document this better on the Releases page?)

## With reference to
1. From @ElleKayEm https://github.com/apprenticeharper/DeDRM_tools/issues/1328#issuecomment-712930550
