# Twinkle Cursor

![Twinkle Cursor pet reactions](twinkle-promo.gif)

A little desktop pet that follows your pointer, rolls when you scroll and curls up when you take a break.

## Free vs Pro

| Feature | Free | Pro |
| --- | --- | --- |
| Desktop pet | Black cat | All 8 pets |
| Animated previews | All 7 Pro pets | Select any pet directly |
| Sound effects | Off | On/off and volume controls |
| Pet size | 40% to 160% | 40% to 160% |
| Cursor indicator | All styles, size and darkness | All styles, size and darkness |
| Yarn ball | On/off | On/off |
| Movement, clicks, scrolling, dragging and sleep | Included | Included |
| Price | Free | $4.99 once |

**[Buy Pro ($4.99)](https://shohagranas.gumroad.com/l/pzfpph)** · One-time purchase

## Download 2.2.7

Version 2.2.7 uses the Twinkle Cursor name throughout the app and bundles its icons and fonts locally. Ubuntu users upgrading from 2.2.6 should close Playground before updating, then sign out and back in once. Your saved preferences and license carry over.

The black cat is resizable for free. Drag **Pet size** in Playground from 40% to 160%. The default is 100%, and your choice stays saved after restarting. Pro unlocks the other seven pets and sound.

Free and Pro use the same installer. No key is needed to start.

| Platform | Download |
| --- | --- |
| Windows 10 or 11, x64 | [Windows setup EXE](https://github.com/shohagranasuvo/twinkle-cursor-releases/releases/download/v2.2.7/Twinkle-Cursor-Setup-x64.exe) |
| Mac with Apple silicon | [Apple silicon DMG](https://github.com/shohagranasuvo/twinkle-cursor-releases/releases/download/v2.2.7/Twinkle-Cursor-arm64.dmg) |
| Mac with Intel processor | [Intel DMG](https://github.com/shohagranasuvo/twinkle-cursor-releases/releases/download/v2.2.7/Twinkle-Cursor-x64.dmg) |
| Ubuntu 26.04 x64, GNOME 50 on Wayland | [Ubuntu .deb (recommended)](https://github.com/shohagranasuvo/twinkle-cursor-releases/releases/download/v2.2.7/twinkle-cursor_2.2.7-1_amd64.deb) · [tar.gz](https://github.com/shohagranasuvo/twinkle-cursor-releases/releases/download/v2.2.7/Twinkle-native-gnome50-amd64.tar.gz) |

[Release notes](https://github.com/shohagranasuvo/twinkle-cursor-releases/releases/tag/v2.2.7) · [SHA-256 checksums](https://github.com/shohagranasuvo/twinkle-cursor-releases/releases/download/v2.2.7/SHA256SUMS)

## Cursor indicator

Open **Playground → Indicator** to mark the exact click position. Choose **Dot**, **Ring** or **Cross**. Adjust **Size** from 8 to 24 px and **Darkness** from 0% (white) to 100% (black). The light and dark previews update as you drag. These controls work in every edition, independently of pet size.

- **On** follows the pointer and stays visible when it stops. The default is an 8 px dot at 75% darkness.
- **Auto** shows the marker only while you move during a pet reaction. It disappears within about 100 ms after you stop.
- **Off** hides the marker. Pet reactions and click ripples still work.

Choose **Done** to close the panel. Twinkle remembers your choices after restart. On Ubuntu, sign out and back in once after updating the GNOME extension.

![Cursor indicator settings with light and dark previews](docs/2.2/indicator.png)

### Update reminders

Update reminders are available from version 2.2.5. If you have an older version, install 2.2.7 manually. Twinkle checks the public GitHub Latest release in the background up to once a day after a successful check. It retries later if offline. Drafts, pre-releases and individual commits do not trigger updates.

When a newer version is available, choose **View release** in Playground to open GitHub or **Later** to hide the banner for this session. Desktop notifications depend on your OS settings. Twinkle never downloads or installs updates automatically. The version check does not send your license or device identifier.

## Installation

**Upgrading?** Quit the previous version before installing. Your preferences stay saved. Without a license, Twinkle Cursor starts on Free with the black cat, sound off and your saved size. Activating Pro restores your saved choices.

**Windows** — Windows Setup now asks the running Twinkle Cursor tray app to quit before replacing the Playground and cursor helper. If either file remains locked, Setup stops before copying the update.

If the old installer shows **DeleteFile failed, code 5**, cancel it. Right-click Twinkle Cursor in the notification area, choose **Quit**, then run the new 2.2.7 installer. Closing the Playground window alone leaves the tray app running. Avoid **Skip this file**.

Run the setup EXE. Choose whether to create a desktop shortcut and start at sign-in. Closing the Playground keeps your pet in the notification area. Use the tray to quit. The installer is unsigned and requires the Microsoft Visual C++ x64 runtime.

**macOS** — Quit Twinkle Cursor from the menu bar before upgrading. Open the DMG and drag Twinkle Cursor to Applications. Eject the disk, then open the app. Use the menu bar icon to reopen the Playground or quit. Both builds use ad hoc signatures. Gatekeeper may block them because Apple has not notarized them.

**Ubuntu .deb (recommended)** — Open the downloaded file with App Center and click **Install**. Open **Twinkle Cursor** from Applications. If prompted, sign out and back in once to load the desktop pet. When switching from the tar.gz version, close the previous Playground first. The new launcher backs up the managed installation and keeps your preferences.

You can also install from the folder containing the download with `sudo apt install ./twinkle-cursor_2.2.7-1_amd64.deb`. Remove it through App Center or with `sudo apt remove twinkle-cursor`.

**Ubuntu tar.gz (per-user alternative)** — Install libsdl2-2.0-0, desktop-file-utils and python3-gi. Extract the archive, open a terminal in the extracted folder and run `./install.py setup`. Sign out and back in once. Open **Twinkle Cursor** in Applications. From the same folder, run `./install.py verify` to check the installation or `./install.py uninstall` to remove it.

## Activate or remove Pro

1. [Buy Pro for $4.99](https://shohagranas.gumroad.com/l/pzfpph) and copy the license key from your Gumroad receipt.
2. In Playground, choose **Unlock Pro → Enter license key**. Paste the key and select **Activate Pro**.
3. After verification, select any pet. To return to Free, select **Pro unlocked ✓ → Remove license**.

First activation requires internet. The app saves the verified key locally across restarts and updates. It sends the key to Gumroad to check the license. A connection failure keeps a previously verified license active. A confirmed invalid, refunded or charged-back license returns to Free.

New and renewed licenses use a device identifier to protect the local license file. The identifier stays on your computer. If you move to a new device, enter your Gumroad key there.

## Preview Pro pets

Click any locked pet to watch its animation. Use **Prev** and **Next** or the arrow keys to browse all seven Pro pets. Press **Esc** or choose **Later** to close the preview. Your black cat stays on the desktop.

![Rabbit preview in the Free edition](docs/2.2/preview.png)

![The eight pets](docs/2.1/pets.png)

[Watch the demo](twinkle-demo-linkedin.mp4)

| Try this | What the pet does |
| --- | --- |
| Move slowly, then quickly | Walks, then runs |
| Left, right or middle click | Raises one or both paws with a brief tap ripple |
| Hold and drag, then release | Stretches and lets go |
| Scroll | Rolls in response |
| Shake gently or quickly | Plays a species-specific reaction or spins and falls |
| Open an app or press **L** in Playground | Shows a short loading pose |
| Leave the pointer still | Sits, rests and falls asleep |

Developed by **Shohag Rana** · [GitHub](https://github.com/shohagranasuvo) · [LinkedIn](https://www.linkedin.com/in/shohag-rana-suvo-81041528b/)

This repository hosts public releases only. Source code is private.
