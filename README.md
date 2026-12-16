# Kuura

**A light, good-looking desktop for Windows.** Kuura gives your PC a clean dock, desktop widgets, a top
island, a control center and its own Start menu, and it stays so light that you won't notice it running.

![Kuura on the desktop](kuvat/desktop.jpg)

### [⬇ Download Kuura](https://github.com/US213/Kuura/releases/latest/download/Kuura.exe)

The link always gives you the latest version. Free, no ads, no account.

---

## Installing

1. **Download** `Kuura.exe` from the link above.
2. **Double-click** it. Kuura installs itself into its own folder and starts. No administrator rights are
   needed.
3. If Windows says *"Windows protected your PC"*, choose **More info** → **Run anyway**. The warning appears
   because Kuura is a small independent program without a paid code-signing certificate.

Want Kuura to be there every time you turn on your PC? Switch on **Settings → General → Start with
Windows**.

Kuura speaks Finnish, Swedish and English and picks the language from your computer. You can change it in
**Settings → General**.

## What's in Kuura

![The dock](kuvat/dock.png)

- **Dock** – your favourite apps at the bottom of the screen. Icons grow under the mouse, open apps get a
  dot, a running game shows up with its own name and icon, and the dock can hide itself. Files and folders
  can be pinned from File Explorer's right-click menu. Hold the mouse over an icon to see live previews
  of its windows. A small power button opens shut down, restart and sleep. Kuura can replace the Windows taskbar completely.
- **Widgets** – clock, calendar, weather, world clock, countdown, timer, note, to-do, music, picture,
  system, network, disks, shortcuts, apps and websites, games, recent files and Earth. Each comes in three sizes and they snap
  neatly into a grid.
- **Top island** – what's playing, volume and brightness changes, and a clock at the top of the screen.
- **Start menu** – search apps, settings and files. Opens with the Windows key or the
  first icon in the dock, and has a one-click shut down button.
- **Control center** – Wi-Fi, Bluetooth, sound, dark mode, screenshot and lock in one click.
- **Wallpapers** – a new picture of the day automatically if you like, topics to choose from (nature,
  space, mountains…), a search of your own, or your own picture. The lock screen gets the same look, without Windows' ads.
- **Animated wallpapers** – ten moving backgrounds drawn by your graphics card, from silk and northern lights to
  a planet and dunes. They stop by themselves when a window covers the desktop or a game is running.
- **Lights and fans** – if your PC has RGB lighting or controllable fans, Kuura finds them and you can
  adjust them right from the control center. If it doesn't, the section isn't shown at all.
- **Game and video mode** – Kuura steps aside when a game or video is full screen.
- **Lighten Windows** – if you want, Kuura closes heavy parts of Windows it replaces, such as Windows' own
  widgets and needless background activity.
- **Three languages** – suomi, svenska and English.

| Start menu | Control center |
|---|---|
| ![Start menu](kuvat/start.jpg) | ![Control center](kuvat/control-center.jpg) |

| Widgets | Settings |
|---|---|
| ![Widget gallery](kuvat/widgets.png) | ![Settings](kuvat/settings.jpg) |

## Light

Kuura is built with Windows' own tools. There is no browser engine inside and no extra background
programs. On the test machine it starts in about half a second and uses about 70 MB of memory. A widget
only does work while it is on the desktop.

## Updates itself

Every few hours Kuura checks this page for a new version. The new version is downloaded in the background
and switched to unnoticed while you're not using the PC. All your settings stay. If a new version should
fail to start for some reason, Kuura goes back to the previous one by itself.

You can also check by hand: **Settings → About → Check for updates**.

## Privacy

Kuura doesn't collect your data or send it anywhere. It only goes online in these cases:

| Where | Why |
|---|---|
| GitHub | checking for updates |
| Open-Meteo | weather, if the weather widget is in use |
| Bing and wallhaven | wallpapers, if you choose them |
| NASA | pictures of the Earth, if you use the Earth widget or the Planet wallpaper |
| Websites you add yourself | the site's own icon, once, when you add it to a widget |
| ipapi.co / ipinfo.io | your country for the language, once on the very first start |

Your settings stay on your own computer, in the folder `%APPDATA%\Kuura`.

## Uninstalling

Open **Settings → About → Remove Kuura…**. Kuura asks you twice to make sure, so a slip of the mouse
does nothing. Then it removes itself completely: the program, all its settings, starting with Windows and
its right-click menu item. Windows settings Kuura changed are put back and the Windows taskbar returns.

OpenRGB and FanControl, if Kuura installed them for your lights and fans, are programs of their own and
stay. You can remove them in Windows Settings under Apps.

## Requirements

Windows 10 or 11. Nothing else.

---

The wallpaper in the pictures was made for Kuura. [Download it for yourself](kuvat/kuura-wallpaper.jpg).
