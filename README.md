# South Park Rally: Bigger, Longer & Faster

*South Park Rally* for the **PS Vita** and for **Windows**, at 60 frames per second, with online races between the two. It is a new engine that plays the data of your own Dreamcast disc.

<p align="center"><img src="screenshots/title.png" width="720" alt="The title picture"></p>

> [!IMPORTANT]
> **There are no game files here.** You need your own copy of the game: *South Park Rally* for the Dreamcast, American version. Everything is made from it, on your own Vita or PC. Nothing is uploaded.
>
> This repository holds the downloads, this guide and the issues page.

**[Download the latest release](https://github.com/CydVilla/South-Park-Rally-Bigger-Longer-Faster/releases/latest)**

<p align="center">
<img src="screenshots/coaster.png" width="270" alt="A race on the roller coaster"> <img src="screenshots/volcano.png" width="270" alt="A race at the volcano"> <img src="screenshots/forest.png" width="270" alt="A race in the forest">
<img src="screenshots/drivers.png" width="270" alt="Choosing a driver"> <img src="screenshots/split-screen.png" width="270" alt="Four people on one screen"> <img src="screenshots/start.png" width="270" alt="Before the start">
</p>

All pictures are from a real PS Vita.

## What is in it

**Everything of the original**
- The Championship with its 14 events, Mini Championship, Arcade, time trial and Ass Battle
- All tracks, drivers, pick ups and unlocks, with the music, voices and scenes
- The menus in English, French, German and Spanish; the voices are English
- With the PC game's disc as well: the PC version of five tracks, and the voices of Mrs. Crabtree, Chicken Lover and the Tractor that only the PC game has

**New**
- **Online races** for 2 to 4 people, PS Vita and Windows together: open races in a list, private ones by a code. If you lose the connection, you can come back into the race.
- **Your own name** for races with friends. Open races show a character's name instead.
- **Races nearby,** in your own network and without a server
- **Vita to Vita,** without a router: 2 to 4 consoles close together, PlayStation TV too
- **Split screen** for 2 to 4 people with controllers, on Windows and PlayStation TV
- **Team races,** RED against BLUE
- **Football,** two against two, by rules that lie unused in the PC version
- **Ghosts and saved games as files:** race a friend's best time, or take your game from the Vita to the PC and back
- **A phone as the memory card,** with its little screen, in your own Wi-Fi
- Eight cars in a race instead of six, faster speed classes, mirrored tracks, three levels of difficulty, your own sets of rules, track series and replays. The first start asks for **ORIGINAL** or **MODERN**; `RULES: ORIGINAL` plays it as it was.
- Several control schemes, or your own buttons, and the rear touch pad if you like
- **On the Vita:** tap the menus, write names and codes with its own keyboard, and steer by tilting if you like

**On Windows**
- Up to 4K, full screen, wide screens, and frame rates as high as your monitor's
- Anti-aliasing, textures that stay sharp in the distance, and sharper textures if you like
- Xbox, PlayStation and Switch controllers, or the keyboard with keys of your choice

## What you need

| | |
|---|---|
| **The game** | *South Park Rally* for the Dreamcast, **American version (T-8116N)**, as a disc image of your own: a `.gdi` or `.cue` file with its track files in the same folder. Other versions do not work. |
| **Optional** | The PC game as an `.iso` or CloneCD's `.img`, for its version of five tracks and three drivers' voices. Without it nothing of the Dreamcast game is missing |
| **For the Vita** | A PS Vita that runs homebrew, with [VitaShell](https://github.com/TheOfficialFloW/VitaShell). About 750 MB of free space for the setup on the Vita itself, of which 310 MB stay in use. The PC game takes about 200 MB more, of which 35 MB stay. If you use a PC for the setup, about 400 MB are enough |
| **For Windows** | Windows 10 or 11 (64 bit), and about 1.5 GB of free space |

Tested on a PS Vita Slim with firmware 3.65. Other models and firmwares should work, but nobody has tried them yet. The same goes for the PlayStation TV with its split screen for up to four players, and for races from Vita to Vita between two consoles.

## Downloads

| File | What it is |
|---|---|
| `….vpk` | **For the PS Vita.** The app, which makes the game's files from your own disc images itself |
| `…-setup-….zip` | **For Windows.** Makes the game's files from your disc. It can make those for the Vita too |
| `…-server-….zip` | Only if you want to run a server at home |
| `SHA256SUMS` | Checksums of the three |

"Source code (zip)" and "(tar.gz)" are added by GitHub itself. They hold only this page.

## Setup

### On the PS Vita

1. Install the `.vpk` with VitaShell, and start the game once. It makes the folder for your disc image and says what belongs there.
2. Make an image of your own disc on a PC, a `.gdi` or `.cue` with its track files. Copy all of them, unpacked, into the folder `ux0:data/sprally/disc`. Only this one image may be in there. To save time and 800 MB, you can leave out the files of tracks 1, 2 and 3.
3. If you have the PC game too, copy its `.iso` or `.img` into the same folder now. Adding it later means that you need both images there again.
4. Start the game. It makes its files in a few minutes and shows how far it is. Leave it open: it does not go on while you are in another app. If you have to stop, the next start goes on from there.
5. At the end it asks whether to delete the images, which are not needed any more. They stay unless you say so.

### On Windows

1. Download the setup ZIP and unpack all of it.
2. Double-click **Start setup.bat**. Windows may warn of an unknown publisher, because the programs are not signed: choose **More info** and **Run anyway**.
3. Type **1** for this PC.
4. Choose your Dreamcast game. Then choose the PC game, or Cancel if you have none.
5. Wait some minutes. The finished folder opens by itself.
6. Open the folder **Game for this PC** and double-click **Play South Park Rally Bigger Longer Faster**. You can move that folder wherever you like, as long as everything in it stays together.

### Files for the Vita, made on a PC

This is for you if you would rather let the PC do the work, or if you want the icon and pictures of your disc on the Vita.

1. Start the setup as above and type **2** for the Vita, or **3** for both.
2. In VitaShell, press SELECT to connect by USB.
3. Copy the folder `sprally` into the folder `data` of the memory card. `ux0:data/sprally/files.txt` must be there afterwards.
4. Copy `sprally.vpk` from the finished folder to the Vita. Disconnect, and install it with VitaShell.

### Updates

**Windows:** download the new setup, start it and type **1**. If the files from your disc still fit, it replaces only the program, in a moment. If not, it tells you which folder to delete, and makes everything again from your disc. If you have moved the folder **Game for this PC**, first put it back into **South Park Rally Bigger Longer Faster** in your user folder.

**PS Vita:** install the new `.vpk` over the old one. If the game's files are from an earlier version, the game says so at its start. With your disc image in `ux0:data/sprally/disc` (and the PC game's, if you use it) it offers to make them again, which takes a few minutes.

If a PC made your files, or to keep the icon and pictures from your disc, do this instead:

1. Delete `sprally` and `sprally.vpk` from the finished folder on your PC.
2. Download the new setup and run it with **2**.
3. Copy both to the Vita as before.

**To add the PC game later on the Vita,** copy both images into `ux0:data/sprally/disc` and start the game. It asks before it makes its files again. **On a PC,** do the same as for an update of the game's files: delete them, and run the setup with both discs.

Your saved games and settings stay. For online races, everybody needs the same version. 1.2.0 cannot race with 1.0.0 and 1.1.0, whose rules were a little different.

## Controls

These are the first settings. The buttons of the Vita and of a controller can be changed under **OPTIONS → CONTROLS**, the keys under **OPTIONS → KEYBOARD**.

| | PS Vita | Controller on Windows | Keyboard |
|---|---|---|---|
| Steer | Left stick or arrows | Left stick or arrows | Arrow left, right |
| Accelerate | ✕ | A / ✕ | Arrow up |
| Brake, reverse | □ | X / □ | Arrow down |
| Handbrake | R | RT / R2, or RB / R1 | Space |
| Use pick up | L | LT / L2 | E |
| Next pick up | △ | Y / △ | Q |
| Throw what you carry | ○ | B / ○ | F |
| Look around, behind | Right stick | Right stick; LB / L1 | C |
| Reset the car | Hold SELECT | Hold Back | Hold Backspace |
| Pause | START | Start | Escape |

On Windows, **F11** or **Alt+Enter** switches full screen, and **F12** saves a screenshot. Resolution, anti-aliasing and frame rate are under **OPTIONS → VIDEO**.

## Playing with others

**PLAY WITH OTHERS → ONLINE** finds open races, opens one of your own, or joins a friend's by its code. You need no account.

Races go through a server, so **other players never see your internet address**. What the server sees and keeps is in [PRIVACY.md](PRIVACY.md).

**Vita to Vita** needs no router and no internet, only Wi-Fi switched on in the Vita's settings. Choose it under **PLAY WITH OTHERS** on both consoles, and answer **Yes** when the Vita asks whether it may leave your network. It comes back by itself when you are done.

**Your own server:** the server ZIP makes any Windows PC one for you and your friends. For people outside your home, your router has to let UDP port 27614 through to that PC. Everybody who uses it learns the address of your home's line, so give its code only to people you know.

## If something goes wrong

- **The setup or the game refuses the disc.** Only the American Dreamcast version works, as `.gdi` or `.cue`. Unpack ZIP files first, and keep all track files beside it. The window says what it did not like.
- **The setup stopped.** Start it again and choose the same files. It goes on where it was.
- **The app says that files are missing.** The folder has to be `ux0:data/sprally`, not `ux0:data/sprally/sprally`.
- **You cannot join a friend's race.** Both of you need the same version of the game, and files made by it: see [Updates](#updates). Only a race on one of the PC game's tracks needs that disc on both sides; everything else works with or without it.

Anything else: **[open an issue](https://github.com/CydVilla/South-Park-Rally-Bigger-Longer-Faster/issues)**. Please do not ask for game files or post links to them there.

## Support

The game is free and stays free. If you like my work on the port, you can support me on PayPal. Donations are voluntary and unlock nothing.

[![Support me on PayPal](https://img.shields.io/badge/PayPal-Support%20Me-00457C?style=for-the-badge&logo=paypal&logoColor=white)](https://paypal.me/villacv)

## Credits

- **The original game:** Tantalus Interactive (developer) and Acclaim (publisher)
- **[VitaSDK](https://vitasdk.org/)**, which the Vita app is built with
- **[SDL](https://www.libsdl.org/)**, for the Windows version
- **[Monocypher](https://monocypher.org/)**, for the encryption of online races
- **TheFloW, Rinnegatamante** and everybody else who made homebrew on the PS Vita possible

## Terms

Free to download and play. Please do not sell it, publish changed versions of it or upload it elsewhere without asking: link to this page instead. The whole text is in [TERMS.txt](TERMS.txt). The licences of the libraries are in each download.

This is an unofficial fan project. It is not made, supported or approved by the owners of *South Park* or of the original game.
