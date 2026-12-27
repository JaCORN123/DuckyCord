# DuckyCord

Adds a few things to the new Discord for Windows ("Phoenix"), with a gear button beside the message box to switch each one on or off.

- **Deleted messages** stay on screen, marked in red. Clear one, a channel, or all of them whenever you like.
- **Edit history** shows what a message said before it was edited.
- **Friend and server alerts** tell you when a friend or server is gone from your list.
- **Clean links** removes tracking from links you copy.
- **Random file names** hides the names of files before you send them, with a button on each file. (this part was vibecoded af)

DuckyCord is not made by Discord or connected with it.

## Install

1. Download `DuckyCord-Setup.exe` from this project's **Releases** page and run it.
2. Click **Open Discord**. The first time, Windows asks you to allow the certificate.
3. From then on, open Discord with the DuckyCord shortcut. If Discord starts by itself with Windows, opening DuckyCord restarts it.

To remove it, use **Settings > Apps > Installed apps** in Windows. That removes the certificate and everything it saved.

## What it saves

In its own folder (`%LOCALAPPDATA%\Programs\DuckyCord\data`): your settings, its certificate, the ids of kept messages (not their text), your friends' names and ids so it can tell when one is gone, and a short log without names or messages. It has no accounts, no tracking, and no updates of its own.

## Known limits

- The gear only shows where there is a message box.
- With Discord in a language other than English, you just have to hope it works correctly, i vobecoded that part like a mf (jci)
- Renaming a file briefly shows Discord's own rename window. A file sent before its button turns blue goes out with its real name. Also typing while this box shows may change the file extension on accident, causing a bug. Just take it slowly, I'm too lazy to fix it.


## Licence

DuckyCord is free to use but closed source. Copyright (c) 2026 JaCORN123, all rights reserved: see `LICENSE`. The installer also includes Node.js, which has its own licence: see `NODE-LICENSE.txt`.
