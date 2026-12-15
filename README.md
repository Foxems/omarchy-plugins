<p align="center">
  <img src="assets/cover.webp" width="100%" alt="Omarchy Plugins by Foxems — Switchboard, Daybook, Taskline, Relay and Wallpaper Reel">
</p>

<p align="center">
  <b>Five plugins for <a href="https://omarchy.org/">Omarchy</a>.</b><br>
  Launch a project, plan your week, inspect apps, tune your panels or set a live wallpaper.<br>
  Install them separately or use them together.
</p>

<p align="center">
  <a href="#01--switchboard">Switchboard</a> &nbsp; / &nbsp;
  <a href="#02--daybook">Daybook</a> &nbsp; / &nbsp;
  <a href="#03--taskline">Taskline</a> &nbsp; / &nbsp;
  <a href="#04--relay">Relay</a> &nbsp; / &nbsp;
  <a href="#05--wallpaper-reel">Wallpaper Reel</a> &nbsp; / &nbsp;
  <a href="#updates-and-removal">Updates and removal</a>
</p>

<p align="center"><img src="assets/divider.svg" width="100%" alt=""></p>

## 01 · Switchboard

<a href="https://github.com/Foxems/omarchy-switchboard"><img width="100%" src="https://raw.githubusercontent.com/Foxems/omarchy-switchboard/main/preview.webp" alt="Switchboard open above the dock with pinned applications, a project folder and its GitHub repository"></a>

**A launcher behind the dock’s Apps button.** Pin a project folder beside its GitHub repo, jump to a window on another workspace or copy a calculation without opening a terminal.

Start with the **built-in Omarchy dock** enabled. The regular Omarchy menu keeps its shortcut.

```sh
omarchy plugin install https://github.com/Foxems/omarchy-switchboard.git --enable
```

Click **Apps** and type `@` to find an open window, `> wifi` to open network settings or `(48 + 12) * 1.21` to calculate a total. Press **Enter** to copy the result.

[Explore Switchboard](https://github.com/Foxems/omarchy-switchboard) · [Keyboard controls](https://github.com/Foxems/omarchy-switchboard#controls) · [Pin a project](https://github.com/Foxems/omarchy-switchboard#projects) · [Calculator](https://github.com/Foxems/omarchy-switchboard#calculator)

<p align="center"><img src="assets/divider.svg" width="100%" alt=""></p>

## 02 · Daybook

<a href="https://github.com/Foxems/omarchy-daybook"><img width="100%" src="https://raw.githubusercontent.com/Foxems/omarchy-daybook/main/preview.png" alt="Daybook showing a December calendar alongside timed appointments and an all-day task"></a>

**A planner behind the bar clock.** Check the week, drag an appointment to another day or search past notes. Your agenda stays on your machine. Calendar imports and subscriptions are optional.

Start with the **stock Omarchy clock** on the bar and **Python 3** installed. Daybook takes the clock’s place.

```sh
omarchy plugin install https://github.com/Foxems/omarchy-daybook.git --enable
```

Click the **clock**, press **Enter** and type `Tomorrow 14:30 Coffee #personal ~10m`. Check the preview and press **Enter** again. Daybook will remind you at 14:20.

[Explore Daybook](https://github.com/Foxems/omarchy-daybook) · [Week view](https://github.com/Foxems/omarchy-daybook/blob/main/assets/week.png) · [Quick Add](https://github.com/Foxems/omarchy-daybook#plan-your-day) · [Calendar sync](https://github.com/Foxems/omarchy-daybook/blob/main/CALENDARS.md)

<p align="center"><img src="assets/divider.svg" width="100%" alt=""></p>

## 03 · Taskline

<a href="https://github.com/Foxems/omarchy-taskline"><img width="100%" src="https://raw.githubusercontent.com/Foxems/omarchy-taskline/main/assets/cpu.webp" alt="Taskline’s CPU page inside Switchboard, shown with sample data"></a>

**A task manager on the bar.** Click the pulse icon for CPU, memory, disk and network activity. Right-click for the process list. Filter by window title, pause the list or end a stuck task.

Requires **Python 3**. The sampler stops when the panel closes.

```sh
omarchy plugin install https://github.com/Foxems/omarchy-taskline.git --enable
```

With Switchboard 0.6.0 and Taskline 0.2.0 or later, click **Tasks** beside **Plugins** or type `> tasks` to open Taskline inside the launcher. Return to the same search with **← Switchboard**.

[Explore Taskline](https://github.com/Foxems/omarchy-taskline) · [Find a task](https://github.com/Foxems/omarchy-taskline#find-a-task) · [Performance](https://github.com/Foxems/omarchy-taskline#performance) · [Reading the numbers](https://github.com/Foxems/omarchy-taskline#reading-the-numbers)

<p align="center"><img src="assets/divider.svg" width="100%" alt=""></p>

## 04 · Relay

<a href="https://github.com/Foxems/omarchy-relay"><img width="100%" src="https://raw.githubusercontent.com/Foxems/omarchy-relay/main/preview.webp" alt="Relay music controls, remaining agent quotas and a live network graph"></a>

**Five panels with one settings icon.** Check Bluetooth batteries, set a music sleep timer, see network traffic without revealing your IP, adjust a display or compare agent quotas.

Start with the **built-in Omarchy bar**. Relay uses your existing layout and takes the bar slot. Factory, Tavily and Firecrawl readings need Python 3 and their respective API keys.

```sh
omarchy plugin install https://github.com/Foxems/omarchy-relay.git --enable
```

Click the **three sliders** to switch any panel back to its original version. Disabling Relay restores the built-in bar.

[Explore Relay](https://github.com/Foxems/omarchy-relay) · [Settings](https://github.com/Foxems/omarchy-relay/blob/main/assets/relay.webp) · [Music](https://github.com/Foxems/omarchy-relay#bluetooth-and-music) · [Agent quotas](https://github.com/Foxems/omarchy-relay#agents)

<p align="center"><img src="assets/divider.svg" width="100%" alt=""></p>

## 05 · Wallpaper Reel

<a href="https://github.com/Foxems/omarchy-wallpaper-reel"><img width="100%" src="https://raw.githubusercontent.com/Foxems/omarchy-wallpaper-reel/main/preview.webp" alt="Wallpaper Reel gallery with Blue Hour selected and Afterglow active"></a>

**A different reel on each display.** Preview a clip, adjust its framing or rotate favorites. Steam is optional. Local Workshop discovery supports ordinary media, not interactive projects.

Requires Python 3.12+, Qt Multimedia, FFmpeg and Bubblewrap. Open **Reel** in Switchboard 0.6.2 or run `omarchy-shell foxems.wallpaper-reel open`.

```sh
omarchy plugin install https://github.com/Foxems/omarchy-wallpaper-reel.git --enable
```

[Explore Wallpaper Reel](https://github.com/Foxems/omarchy-wallpaper-reel) · [Workshop](https://github.com/Foxems/omarchy-wallpaper-reel#workshop) · [Performance](https://github.com/Foxems/omarchy-wallpaper-reel/blob/main/PERFORMANCE.md)

<p align="center"><img src="assets/divider.svg" width="100%" alt=""></p>

## Updates and removal

This repository is a catalog. Each plugin lives in its own repository and runs inside the Omarchy shell with your user permissions. Review the source before installing or updating.

| Plugin | Update | Disable | Uninstall |
| --- | --- | --- | --- |
| Switchboard | `omarchy plugin update foxems.switchboard` | `omarchy plugin disable foxems.switchboard` | `omarchy plugin remove foxems.switchboard` |
| Daybook | `omarchy plugin update foxems.daybook` | `omarchy plugin disable foxems.daybook` | `omarchy plugin remove foxems.daybook` |
| Taskline | `omarchy plugin update foxems.taskline` | `omarchy plugin disable foxems.taskline` | `omarchy plugin remove foxems.taskline` |
| Relay | `omarchy plugin update foxems.relay` | `omarchy plugin disable foxems.relay` | `omarchy plugin remove foxems.relay` |
| Wallpaper Reel | `omarchy plugin update foxems.wallpaper-reel` | `omarchy plugin disable foxems.wallpaper-reel` | `omarchy plugin remove foxems.wallpaper-reel` |

Removing a plugin leaves your [Switchboard pins](https://github.com/Foxems/omarchy-switchboard#restore) and [Daybook entries and backups](https://github.com/Foxems/omarchy-daybook#data-and-restore) in place.

<p align="center"><sub>By <a href="https://github.com/Foxems">Foxems</a> · Built for Omarchy 4.6.1 · English / Czech · <a href="https://github.com/Foxems/omarchy-themes">Browse my Omarchy Themes</a></sub></p>
