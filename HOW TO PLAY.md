# How to run Hearthfire Chronicle

## On a Mac

The game is already installed as **Hearthfire Chronicle** in your Applications folder (`~/Applications/Hearthfire Chronicle.app`).

1. Open **Finder**, choose **Go → Home**, then open **Applications**.
2. Double-click **Hearthfire Chronicle**.
3. The first time only: if macOS says it can't check the app for malicious software, right-click the app, choose **Open**, then click **Open** again.

You can also press **Cmd+Space**, type `Hearthfire`, and press **Return**.

**Keep it in the Dock:** while the game is open, right-click its icon in the Dock and choose **Options → Keep in Dock**. Or drag the app from the Applications folder onto the Dock.

**Installing on another Mac:** copy `Hearthfire Chronicle for Mac.zip` (in `dist/`) to that Mac, double-click it to unzip, drag **Hearthfire Chronicle.app** into **Applications**, then open it as in step 3 above the first time.

## On Windows

1. Copy `Hearthfire Chronicle for Windows.zip` to the PC.
2. Right-click it and choose **Extract All**, then **Extract**.
3. Open the **Hearthfire Chronicle** folder and double-click **Hearthfire Chronicle.exe**. Keep the `.dll` files in the same folder.
4. If Windows SmartScreen says it protected your PC, click **More info**, then **Run anyway**.

To pin it: right-click **Hearthfire Chronicle.exe** and choose **Pin to Start** or **Pin to taskbar** (on Windows 11, choose **Show more options** first).

## In Steam (Mac or Windows)

1. In Steam, click **Games → Add a Non-Steam Game to My Library…**
2. Click **Browse…** and pick the game: on a Mac, `~/Applications/Hearthfire Chronicle.app` (press **Cmd+Shift+G** in the file box and type `~/Applications` to get there); on Windows, `Hearthfire Chronicle.exe` in the folder you extracted.
3. Tick it in the list and click **Add Selected Programs**.
4. Optional: for the library pictures, right-click the game in your library and use **Manage → Set custom artwork**, using the images in `Artwork/Steam` (`portrait.png` for the cover, `hero.png` for the banner, `logo.png` for the logo, `icon.png` for the icon).

Keep the app where it is after adding it: Steam and the Dock both point to that exact place.

## With LÖVE (any computer)

Install LÖVE 11.5 from https://love2d.org, then open `Hearthfire Chronicle.love` with it (on most systems, double-click the file). From this folder you can also run the source directly:

```
vendor/mac/love.app/Contents/MacOS/love game
```

## Once it's running

- **Continue** picks up your tribe; **New tribe** starts a fresh one (your current tribe is retired into the legacy).
- Press **H** in the game for the guide. Space pauses, 1–8 switch tabs, F11 (Ctrl+Cmd+F on a Mac) toggles full screen.
- The game saves itself every 30 seconds and when you quit. Saves live in `~/Library/Application Support/Hearthfire Chronicle/` on a Mac and `%APPDATA%\Hearthfire Chronicle\` on Windows.

## If something goes wrong

- **Mac says the app is damaged or can't be opened:** right-click it and choose **Open**. If that still fails, open **System Settings → Privacy & Security**, scroll down, and click **Open Anyway** next to Hearthfire Chronicle.
- **Windows: blurry or wrongly sized window:** right-click the `.exe`, choose **Properties → Compatibility → Change high DPI settings**, tick **Override high DPI scaling behavior** and choose **System**.
- **No sound:** check Settings in the game (music and sound sliders) and your computer's volume.
