# Android Netrunner

This is where the Windows build of Android Netrunner is published. You only
need one file from here: the launcher. It downloads the game, keeps it up to
date, and starts it for you.

## Install

1. Make a new, empty folder of your own, for example
   `C:\Games\Android Netrunner`. Do not use Program Files, and do not use a folder
   that OneDrive syncs (Documents or the Desktop): OneDrive can hold files the
   launcher is replacing.
2. Open the [latest release](https://github.com/vpr-trn/ANR-releases/releases/latest) and download
   `ANRlauncher.exe` into that folder.
3. Double-click `ANRlauncher.exe`.
4. Windows may show a blue "Windows protected your PC" screen (SmartScreen)
   because the launcher is not signed. Click **More info**, then
   **Run anyway**.

The first run downloads the game, about 115 MB, so give it a minute. Later
updates are usually only about 5 MB.

## Playing

Always start the game with `ANRlauncher.exe`. It checks for a new version,
downloads it if there is one, and then starts the game. Starting
`AndroidNetrunner.exe` directly skips the update check.

If the launcher says **Close Android Netrunner, then press Retry**, close the
game window and press Retry.

## Your decks and settings

Your decks and settings are stored here, not in the game folder:

`%APPDATA%\vpr\AndroidNetrunner\`

(Paste that into the Windows Explorer address bar to open it.) They stay in
place when the game updates.
