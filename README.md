# Tony Ford's Crossroads Rites

A calm dark ritual puzzle game and The Wayfarer's Road story game, by Anthony W. Ford, Jr. (Tony Ford).

**Free to play, not for sale.**

Created and directed by Anthony W. Ford, Jr. (Tony Ford). Lyrics, story and music styles by Anthony W. Ford, Jr. (Tony Ford). Images, art and designs by Tony Ford's AI Team. © Anthony W. Ford, Jr. (Tony Ford).

Every path has a purpose. Every seed has a consequence.

## Download

The Windows, Linux, and Android files are on the **Releases** page of this repository (use Releases in the sidebar, or the Releases heading at the right of the repository page).

- **Windows:** `Tony-Fords-Crossroads-Rites-v4-Windows.exe` — portable, no installer. Double-click to play.
- **Linux:** `Tony-Fords-Crossroads-Rites-v4-Linux.AppImage` — mark it executable, then run it.
- **Android:** `Tony-Fords-Crossroads-Rites-v4-Android.apk` — install it on your phone. You will need to allow installing apps from outside the Play Store.

These files do not include the soundtrack. The game still opens and plays; it stays quiet when no music files are present. If you have music of your own, you can add it. See [Music](#music) below.

## What the game is

There are ten quiet rites in three chapters. You place candles, bones, a lantern, salt, and carved stones on a table to close a door, so what was already sent can walk back home. There is no clock and nothing fails.

- Click an item, then click a place on the table.
- Click a stone to turn it.
- For salt, click one point and then another to lay or lift a line.
- U undoes. Reset starts that rite over. Esc opens the menu.
- Arrows and Enter work too, if clicking is hard on your hands.

![Title](screenshots/title.png)

**The Moon's Order** and the other rites are quiet table puzzles.

![The Moon's Order](screenshots/the-moons-order.png)

![The Salt rite](screenshots/the-salt-rite.png)

**Covers** are picture puzzles made from Tony's art. Click one tile, then another, to swap them. No dragging. Boards are 3×3, 4×4, or 5×5. Wide or tall pictures keep their shape. "Realms Beyond the Crossroads" is a brighter, more magical set. It opens after you finish Chapter I (the first three rites).

![Covers](screenshots/covers.png)

**The Vigil** is a quiet flip-and-match card game from the title screen. With the first set of nine faces, two boards are offered: 3×4 and 4×4. Your best move counts are saved for each size.

![The Vigil](screenshots/the-vigil.png)

**The Wayfarer's Road** is a short choose-your-path story from the title screen, beside The Vigil. You pick one of four travelers and walk a quiet road home. Heart, Wit, Courage, and Spirit may be asked to help, and a twenty-sided die is rolled for uncertain choices. A low roll never ends the walk; it only changes the path. Progress is saved, and you may continue.

![The Wayfarer's Road](screenshots/the-wayfarers-road.png)

![A scene on the road](screenshots/the-wayfarers-road-play.png)

There are 18 marks. "The Return" stays hidden until you finish the last rite.

![Marks](screenshots/marks.png)

The first time you open the game, a short silent clip plays (wide on a landscape screen, tall on a phone). Tap, Esc, or Space skips it. "Don't show again" keeps it off until you choose "Watch intro" on the title screen or in About.

Settings offer music volume, sound volume, a quiet drone if a song file is missing, and four color themes (amber, moon, ember, ash). Progress is saved on your computer or phone.

![About](screenshots/about.png)

## Music

These downloads do not include soundtrack audio. The game is made to run without those files: play continues as usual, and the Soundtrack screen still lists the pieces, but the game stays quiet unless a file is present.

![Soundtrack](screenshots/soundtrack.png)

You may add your own music if you wish. Place audio files in a `music` folder next to the Windows or Linux program, or in the user folder listed below. The game also looks in the music folder that comes with the program, which in these downloads holds the track list but not the audio files. Use the filenames shown on the Soundtrack screen. A quiet drone can be turned on in Settings if a song file is missing.

This music is free for non-commercial use, but it may not be sold, used to generate any type of profit, or be altered in any way, including remixing.

## How to play the Windows, Linux, and Android files

**Windows.** Double-click `Tony-Fords-Crossroads-Rites-v4-Windows.exe`. You do not need to install anything. The first time, Windows SmartScreen may say the app is from an "unknown publisher" and try to block it. That happens because this exe is not signed with a Windows code-signing certificate. Choose More info, then Run anyway, if you trust the file you downloaded.

Progress is saved in:

`%APPDATA%\Tony Ford's Crossroads Rites`

F11 toggles fullscreen. There is no menu bar.

**Linux.**

```
chmod +x Tony-Fords-Crossroads-Rites-v4-Linux.AppImage
./Tony-Fords-Crossroads-Rites-v4-Linux.AppImage
```

The AppImage needs FUSE (`libfuse.so.2`) to run that way. If your system only has FUSE 3, either install the FUSE 2 library, or extract the AppImage and run the program inside:

```
./Tony-Fords-Crossroads-Rites-v4-Linux.AppImage --appimage-extract
./squashfs-root/tony-fords-crossroads-rites
```

Progress is saved in:

`~/.config/Tony Ford's Crossroads Rites`

F11 toggles fullscreen. If you run the program as root, it starts with the sandbox off so it can open at all.

**Android.** Open `Tony-Fords-Crossroads-Rites-v4-Android.apk` on your phone. The app is signed, but not through the Play Store, so your phone will ask you to allow installing unknown apps (often under Settings, for the app you use to open the APK — Files, Chrome, and so on). That warning is expected.

The game is meant to be played sideways (landscape), and it hides the system bars. Minimum Android version: 5.1.

## Licence

The full licence is in [LICENSE.txt](LICENSE.txt).

Created and directed by Anthony W. Ford, Jr. (Tony Ford). Lyrics, story and music styles by Anthony W. Ford, Jr. (Tony Ford). Images, art and designs by Tony Ford's AI Team. © Anthony W. Ford, Jr. (Tony Ford).

Art: Free to use and share, but may not be modified or sold.

This music is free for non-commercial use, but it may not be sold, used to generate any type of profit, or be altered in any way, including remixing.

## How to report a problem

If something is wrong, or you have a question about the game, please open an Issue on this repository. Please say what you were doing, what you expected, and what happened, and mention which file you used (Windows, Linux, or Android) if you can.
