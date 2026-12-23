# Kuura

**A light, good-looking desktop for Windows, Linux and Mac.** Kuura gives your PC a clean dock, desktop widgets, a top
island, a control center and its own Start menu, and it stays so light that you won't notice it running.

![Kuura on the desktop](kuvat/desktop.jpg)

### [⬇ Download Kuura for Windows](https://github.com/US213/Kuura/releases/latest/download/Kuura.exe)

| Your computer | File |
|---|---|
| **Windows** 10 or 11 | [`Kuura.exe`](https://github.com/US213/Kuura/releases/latest/download/Kuura.exe) |
| **Linux** (beta), normal PC | `Kuura-linux-x64.tar.gz` |
| **Linux** (beta), ARM | `Kuura-linux-arm64.tar.gz` |
| **Mac** (beta), Apple M1 or newer | `Kuura-osx-arm64.tar.gz` |
| **Mac** (beta), Intel | `Kuura-osx-x64.tar.gz` |

The Linux and Mac files are on the [downloads page](https://github.com/US213/Kuura/releases). Free, no ads, no account.

---

## What's new in 0.5

**Kuura now also runs on Linux and Mac.** One download for each system, and every version updates itself.

| New | Windows | Linux and Mac (beta) |
|---|:---:|:---:|
| Live previews of open windows in the dock | ✓ | ✓ |
| Eighteen ready styles, your own colours, glass, fonts and buttons, *Surprise me* | ✓ | ✓ |
| 3D glass clock that bends the wallpaper behind it | ✓ | ✓ |
| Sixteen animated wallpapers, remade to look more real | ✓ | ✓ |
| Wallpaper search from the web and a new picture every day | ✓ | ✓ |
| Widgets on several screens, each stays on its own screen | ✓ | ✓ |
| Search that finds settings and files, calculates and converts units | ✓ | ✓ |
| Wi-Fi, Bluetooth and brightness, if the computer has them | ✓ | ✓ |
| One icon per app, notification counters, background programs, Win+1…9 | ✓ | |
| Picture and name of the show or video playing in your browser | ✓ | |
| Separate volume for every app | ✓ | |
| Timers from the search box, shown in the top island | ✓ | |
| Games, apps and websites as widgets | ✓ | apps only |
| Dark mode at sunset, backup of all settings | ✓ | |
| RGB lights and fans | ✓ | |

---

## Installing

### Windows

1. **Download** `Kuura.exe` from the link above.
2. **Double-click** it. Kuura installs itself into its own folder and starts. No administrator rights are
   needed.
3. If Windows says *"Windows protected your PC"*, choose **More info** → **Run anyway**. The warning appears
   because Kuura is a small independent program without a paid code-signing certificate.

Want Kuura to be there every time you turn on your PC? Switch on **Settings → General → Start with
Windows**.

### Linux (beta)

1. **Download** the file for your computer and unpack it.
2. Run `./asenna.sh` in the unpacked folder. It installs Kuura for you only, so no password is needed.
3. Open **Kuura** from your app menu.

Kuura works best on X11. On Wayland it can't see other programs' windows, so there are no window previews.

### Mac (beta)

1. **Download** the file for your Mac and unpack it. Kuura needs macOS 13 or newer.
2. Move **Kuura** to Applications and open it.
3. If macOS blocks it, open **System Settings → Privacy & Security** and choose **Open Anyway**. The reason is
   the same as on Windows: Kuura has no paid certificate.

### Language

Kuura speaks Finnish, Swedish and English and picks the language from your computer. You can change it in
**Settings → General**.

## What's in Kuura

This list is about Kuura for Windows. See [what the Linux and Mac version has](#linux-and-mac) below.

![The dock](kuvat/dock.png)

- **Dock** – your favourite apps at the bottom of the screen. Icons grow under the mouse, open apps get a
  dot, a running game shows up with its own name and icon, and the dock can hide itself. Files and folders
  can be pinned from File Explorer's right-click menu. Hold the mouse over an icon to see live previews
  of its windows, or scroll over it to switch between them. A small power button opens shut down, restart and sleep. Kuura can replace the Windows taskbar completely.
- **Widgets** – clock, calendar, weather, world clock, countdown, timer, note, to-do, music, picture,
  system, network, disks, shortcuts, apps and websites, games, recent files and Earth. Each comes in three sizes and they snap
  neatly into a grid.
- **Glass clock** – the clock widget can be real 3D glass, drawn by your graphics card, that bends the wallpaper behind it.
- **Music and video** – the music widget shows the picture and name of the show or video playing in your browser, for
  example on Netflix, YouTube, Twitch or Yle Areena. When you play a game, it shows the game and how long you have played.
- **Styles** – eighteen ready looks, from light and paper to neon, gold and retro. Mix your own from eighteen colours,
  nine kinds of glass, sixteen fonts, five button shapes and six desktop layouts, save it, or press *Surprise me*.
- **Everything the taskbar does** – one icon per app however many windows it has, recent files and tasks in the right-click
  menu, notifications with a counter, background programs, keyboard language, show desktop and Win+1…9.
- **Top island** – what's playing with a bar you can drag to any point in the song, a running timer, volume and
  brightness, and a clock at the top of the screen. Scroll over it to change the volume. It also tells you when a
  timer is done or a laptop's battery is low.
- **Start menu** – search apps, settings and files, even with a typo. It also calculates (`200+10%`), converts
  units (`10 km to mi`), starts a timer (`timer 10 min`) and locks or shuts down the PC. Opens with the Windows key or
  the first icon in the dock, and has a one-click shut down button.
- **Control center** – Wi-Fi, Bluetooth, sound, dark mode, screenshot and lock in one click. The sound page has a
  separate volume for every app.
- **Dark mode at night** – if you like, Windows turns dark at sunset and light again at sunrise.
- **Backup** – save the dock, widgets, notes and all settings to one file and bring them back on any PC.
- **Wallpapers** – a new picture of the day automatically if you like, topics to choose from (nature,
  space, mountains…), a search of your own, or your own picture. The lock screen gets the same look, without Windows' ads.
- **Animated wallpapers** – sixteen moving backgrounds drawn by your graphics card, from a sunset sea and northern lights to
  a black hole and a snowy cabin. They stop by themselves when a window covers the desktop or a game is running.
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

## Linux and Mac

![Glass clock](kuvat/glass-clock.png)

The Linux and Mac version is new, so it is still a beta. It has:

- the **dock** with open windows, live previews and auto-hide
- **widgets** in three sizes, also on several screens, with photos and the 3D glass clock
- the **top island** with music, volume, brightness, Wi-Fi and Bluetooth
- the **Start menu** that searches apps, settings and files, calculates and converts units
- all eighteen **styles** and sixteen **animated wallpapers**, and wallpapers from the web
- **automatic updates**, just like on Windows

RGB lights, fans and the things that replace parts of Windows are only in the Windows version. The Linux and Mac
version also uses more memory, about 170–230 MB.

## Light

Kuura for Windows is built with Windows' own tools. There is no browser engine inside and no extra background
programs. On the test machine it starts in about half a second and uses about 70 MB of memory. A widget
only does work while it is on the desktop.

## Updates itself

Every few hours Kuura checks this page for a new version. The new version is downloaded in the background
and switched to unnoticed while you're not using the PC. All your settings stay. If a new version should
fail to start for some reason, Kuura goes back to the previous one by itself.

You can also check by hand: **Settings → About → Check for updates** (on Linux and Mac **Settings → General**).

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

Your settings stay on your own computer, in the folder `%APPDATA%\Kuura` (Linux:
`~/.config/Kuura`, Mac: `~/Library/Application Support/Kuura`).

## Uninstalling

**Windows:** open **Settings → About → Remove Kuura…**. Kuura asks you twice to make sure, so a slip of the mouse
does nothing. Then it removes itself completely: the program, all its settings, starting with Windows and
its right-click menu item. Windows settings Kuura changed are put back and the Windows taskbar returns.

OpenRGB and FanControl, if Kuura installed them for your lights and fans, are programs of their own and
stay. You can remove them in Windows Settings under Apps.

**Linux and Mac:** switch off starting with the computer in **Settings → General** and quit Kuura from the dock's
right-click menu. Then delete the program (Linux: `~/.local/bin/kuura` and `~/.local/share/applications/kuura.desktop`,
Mac: **Kuura** in Applications) and the settings folder mentioned above.

## Requirements

Windows 10 or 11, a 64-bit Linux desktop, or macOS 13 or newer. Nothing else.

---

The wallpaper in the pictures was made for Kuura. [Download it for yourself](kuvat/kuura-wallpaper.jpg).
