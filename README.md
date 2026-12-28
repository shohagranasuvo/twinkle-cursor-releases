# Twinkle Cursor

Animated desktop pet companion for **Windows** and **Ubuntu (GNOME 50 on Wayland)**.

Pick a pet and watch it follow your pointer, reach for items as you drag, roll when you scroll, and curl up when you pause — now with a crisp **click-point target dot and tap ripple** so you always see the exact pixel where a click will land.

## Download v2.1.2

| Platform | Download | Requirements |
| --- | --- | --- |
| Windows | [Twinkle-Cursor-Setup-x64.exe](https://github.com/shohagranasuvo/twinkle-cursor-releases/releases/download/v2.1.2/Twinkle-Cursor-Setup-x64.exe) | Windows 10 or 11, x64 |
| Linux | [catcursor-linux-gnome50-amd64.tar.gz](https://github.com/shohagranasuvo/twinkle-cursor-releases/releases/download/v2.1.2/catcursor-linux-gnome50-amd64.tar.gz) | Ubuntu 26.04, GNOME 50 on Wayland, x64 |

[Release notes](https://github.com/shohagranasuvo/twinkle-cursor-releases/releases/tag/v2.1.2) · [SHA-256 checksums](https://github.com/shohagranasuvo/twinkle-cursor-releases/releases/download/v2.1.2/SHA256SUMS)

### Windows

1. Quit any earlier copy from the notification area.
2. Double-click **Twinkle-Cursor-Setup-x64.exe**. Desktop shortcut and **Start Twinkle Cursor in the notification area when I sign in** are enabled by default so it stays installed and active after a one-time setup.
3. Click **Install**. Opening the same installer again launches the existing app without reinstalling.
4. Closing the window keeps the pet running in the notification area. To remove it, quit from the tray and uninstall **Twinkle Cursor** from **Settings → Apps**.

*(The installer is unsigned, so Windows SmartScreen may show a prompt.)*

### Ubuntu (GNOME 50 on Wayland)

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

---

Developed by **Shohag Rana** · [GitHub](https://github.com/shohagranasuvo) · [LinkedIn](https://www.linkedin.com/in/shohag-rana-suvo-81041528b/)

*This repository hosts public releases only. Source code is private.*
