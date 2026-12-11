# Class: Ranked

A small Windows app for keeping score. Make a class, add names, give them points, and the list ranks itself: the higher the points, the higher the rank. You can have as many classes as you want.

## Running it

1. Double-click **Class Ranked.exe**. There's nothing to install.
2. A loading screen plays, then the app opens in its own window.
3. Close the window (or click **Quit**) and the app shuts itself down.

Windows SmartScreen may say the publisher is unknown, because the exe isn't code-signed. Click **More info**, then **Run anyway**.

The window uses Microsoft Edge or Google Chrome if either is installed (Windows 11 has Edge built in). Otherwise it opens in your default browser.

## Using it

- **New class:** click **+ New class** in the tab bar. Click a tab to switch classes.
- **Add someone:** type a name, optionally a starting score, then press **Add** or hit Enter. The name box stays focused so you can keep typing.
- **Change a score:** use **-1, +1, +5, +10**, or **±** for any amount (type a minus to take points away). You can also click a score to set it exactly.
- **Rename or remove:** click a name to rename it, or **×** to remove the person.
- **Class actions:** **Rename**, **Reset scores** (sets everyone back to 0) and **Delete class** are along the top of each class.
- **Ranking:** sorted by points, highest first. Ties share the same rank, and the top three get a gold, silver and bronze strip.
- **Light / dark:** toggle in the top right. It starts from your Windows theme and remembers your choice.
- **Skip the loading screen:** click it or press any key.

## Where your data lives

Everything saves automatically after each change, in:

```
%AppData%\ClassRanked\data.json
```

To back it up or move it to another PC, copy that file. To start fresh, delete it while the app is closed.

## Notes

- The app runs a tiny server on your own computer only (`127.0.0.1`, port 47615). Nothing is sent over the internet.
- If you open the exe while it's already running, it just brings up another window on the same app.
- Because of the fixed port, only one copy runs at a time.

## Building from source

You need [Go](https://go.dev/) 1.24 or newer. The project is three files: `main.go`, `index.html` (embedded into the exe) and `go.mod`.

Windows exe (can be built from any OS):

```
GOOS=windows GOARCH=amd64 CGO_ENABLED=0 go build -ldflags "-H=windowsgui -s -w" -o "Class Ranked.exe" .
```

Linux binary (saves to `~/.config/ClassRanked/data.json`):

```
CGO_ENABLED=0 go build -o class-ranked .
```

The look and animations are all in `index.html`; saving, the local server and window launching are in `main.go`.
