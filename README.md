# Glint

A free screenshot, screen recording and scrolling capture app for macOS 15.2 or later.

- One shortcut for everything: drag for an area, click a window, press Return for the whole screen.
- Annotate with arrows, text, numbered steps, blur and one-click hiding of emails and card numbers.
- Record the screen to MP4 or GIF, capture long scrolling pages, copy text from anywhere on screen.
- Every capture is kept on your Mac and can be found again by the text inside it. Nothing is uploaded.

## Install

1. Download **[Glint.dmg](../../releases/latest/download/Glint.dmg)** and open it.
2. Drag **Glint** onto **Applications**, then open Glint from Applications.
3. The first time, macOS says it cannot verify the app. Click **Done**, open
   **System Settings › Privacy & Security**, scroll down and click **Open Anyway** next to Glint.
   This is needed once.
4. Glint asks for **Screen Recording** access. Allow it and let Glint reopen.

Glint then lives in the menu bar. Press **⇧⌘1** to take a screenshot.

### Or install from Terminal

This does the same and skips step 3:

```sh
curl -L https://github.com/cautoservices/glint-releases/releases/latest/download/Glint.zip -o /tmp/Glint.zip \
  && ditto -x -k /tmp/Glint.zip /Applications && open /Applications/Glint.app
```

## Why macOS shows a warning

Glint is free and is not signed with a paid Apple developer certificate, so macOS cannot check it
automatically. The app is signed with its own certificate, and every update is verified against
a second signing key before it is installed.

## Shortcuts

| Shortcut | What it does |
|---|---|
| ⇧⌘1 | Screenshot |
| ⇧⌘2 | Copy text from the screen |
| ⇧⌘6 | Start or stop a screen recording |
| ⇧⌘7 | Scrolling capture |

All of them can be changed in Settings. Glint updates itself; you can also choose
**Check for Updates…** from its menu.
