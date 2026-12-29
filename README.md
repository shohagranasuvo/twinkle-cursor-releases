# Twinkle Cursor

![Twinkle Cursor promo](twinkle-promo.gif)


![Twinkle Cursor demo](twinkle-demo.gif)

**Buy Pro ($4.99): https://shohagranas.gumroad.com/l/pzfpph**

[Watch the full demo video (twinkle-demo-linkedin.mp4)](twinkle-demo-linkedin.mp4)

![Two cats, four dogs, a hamster and a rabbit from Twinkle Cursor](docs/2.1/pets.png)

Animated desktop pet companion for **macOS (Apple silicon and Intel)**, **Windows 10/11 (x64)** and **Ubuntu 26.04 (GNOME 50 on Wayland, x64)**.

## Free Download (v2.1.2)

Download Twinkle Cursor **free** right here:

| Platform | Download | Requirements |
| --- | --- | --- |
| macOS | [Twinkle-Cursor-arm64.dmg](https://github.com/shohagranasuvo/twinkle-cursor-releases/releases/download/v2.1.2/Twinkle-Cursor-arm64.dmg) | Apple silicon · tested on macOS 15 |
| macOS | [Twinkle-Cursor-x64.dmg](https://github.com/shohagranasuvo/twinkle-cursor-releases/releases/download/v2.1.2/Twinkle-Cursor-x64.dmg) | Intel · tested on macOS 15 |
| Windows | [Twinkle-Cursor-Setup-x64.exe](https://github.com/shohagranasuvo/twinkle-cursor-releases/releases/download/v2.1.2/Twinkle-Cursor-Setup-x64.exe) | Windows 10 or 11, x64 |
| Ubuntu / Linux | [catcursor-linux-gnome50-amd64.tar.gz](https://github.com/shohagranasuvo/twinkle-cursor-releases/releases/download/v2.1.2/catcursor-linux-gnome50-amd64.tar.gz) | Ubuntu 26.04, GNOME 50 on Wayland, x64 |

[Release notes](https://github.com/shohagranasuvo/twinkle-cursor-releases/releases/tag/v2.1.2) · [SHA-256 checksums](https://github.com/shohagranasuvo/twinkle-cursor-releases/releases/download/v2.1.2/SHA256SUMS)

> **Support Twinkle Cursor:** Want to support development or get the Pro package? **[Pro $4.99 on Gumroad](https://shohagranas.gumroad.com/l/pzfpph)**

## Features

- **8 pets** — two cats, four dogs, a hamster, and a rabbit (shown **one at a time**)
- **Sound on/off** — toggle sound effects (with volume control)
- **Yarn ball** — hide or restore the interactive toy independently
- **Size slider** — resize your pet smoothly
- **Click-through** — the desktop overlay never blocks clicks to apps underneath
- **Click-point dot & tap ripple** — clearly see the exact pixel where each click lands
- **Rich reactions** — walk, run, click, drag, scroll, shake, loading pose, and sleep

### Windows (10/11 x64)

1. Quit any earlier copy from the notification area.
2. Double-click **Twinkle-Cursor-Setup-x64.exe**. Desktop shortcut and **Start Twinkle Cursor in the notification area when I sign in** are enabled by default so it stays installed and active after a one-time setup.
3. If Windows SmartScreen appears, click **More info → Run anyway** (the installer is unsigned).
4. Click **Install**. Opening the same installer again launches the existing app without reinstalling.
5. Closing the window keeps the pet running in the notification area. To remove it, quit from the tray and uninstall **Twinkle Cursor** from **Settings → Apps**.

### macOS

1. Open **Apple menu → About This Mac**. Choose **arm64** for an Apple chip or **x64** for an Intel processor.
2. Open the DMG, drag **Twinkle Cursor** into **Applications**, then eject the disk.
3. Open Twinkle Cursor from Applications. The pet follows the visible system pointer. Use the menu bar icon to reopen the Playground or quit.

These builds have ad hoc signatures and are not notarized by Apple. macOS may block the first launch.

### Ubuntu 26.04 (GNOME 50 on Wayland, x64)

1. Extract `catcursor-linux-gnome50-amd64.tar.gz`.
2. Open a terminal in the extracted folder and run:

   ```sh
   ./install.py setup
   ```

3. After a first install or extension update, sign out and back in once. The desktop pet starts automatically at login. Open **Cat Cursor Playground (Linux)** from Applications to change pets or settings.

To verify, pause, or uninstall:

```sh
./install.py verify
./install.py disable   # or enable
./install.py uninstall
```

## Meet your pet

![Windows Playground with the orange cat, yarn ball and eleven reaction previews](docs/2.1/playground.png)

Select a pet at the top right. Switch on **Desktop cursor** to use it outside the Playground. **Yarn ball** hides or restores the toy independently. Adjust **Pet size** with the slider and toggle **Sound** on or off.

| Try this | What the pet does |
| --- | --- |
| Move slowly, then quickly | Walks, then runs |
| Left, right or middle click | Raises one or both paws with a crisp click-point dot and tap ripple |
| Hold and drag, then release | Stretches and lets go |
| Scroll | Rolls in response |
| Shake gently or quickly | Plays a species-specific reaction or spins and falls |
| Open an app or press **L** in Playground | Shows a short loading pose |
| Leave the pointer still | Sits, rests and falls asleep |

### Gallery

![Black cat in the Linux Playground](docs/playground/black.png)
![Orange cat in the Linux Playground](docs/playground/orange.png)
![Rabbit walk controls](docs/playground/rabbit-walk.png)
![Idle, walk, run, sit and loading frames](docs/playground/strips.png)
![Sleeping rabbit](docs/playground/rabbit-sleep.png)

## About

<img src="docs/2.1/info.png" width="670" alt="Info panel showing Shohag Rana and profile links">

Developed by **Shohag Rana** · [GitHub](https://github.com/shohagranasuvo) · [LinkedIn](https://www.linkedin.com/in/shohag-rana-suvo-81041528b/) · [Pro $4.99](https://shohagranas.gumroad.com/l/pzfpph)

*This repository hosts public releases only. Source code is private.*
