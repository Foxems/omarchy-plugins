<p align="center">
  <img src="assets/cover.webp" width="100%" alt="Omarchy Plugins by Foxems — Switchboard and Daybook">
</p>

<p align="center">
  <b>Two shortcuts into your day on <a href="https://omarchy.org/">Omarchy</a>.</b><br>
  Click Apps to pick up a project. Click the clock to plan what comes next.<br>
  Install either plugin on its own or use both together.
</p>

<p align="center">
  <a href="#01--switchboard">Switchboard</a> &nbsp; / &nbsp;
  <a href="#02--daybook">Daybook</a> &nbsp; / &nbsp;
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

## Updates and removal

This repository is a catalog. Each plugin lives in its own repository and runs inside the Omarchy shell with your user permissions. Review the source before installing or updating.

| Action | Switchboard | Daybook |
| --- | --- | --- |
| Update | `omarchy plugin update foxems.switchboard` | `omarchy plugin update foxems.daybook` |
| Restore the original | `omarchy plugin disable foxems.switchboard` | `omarchy plugin disable foxems.daybook` |
| Uninstall | `omarchy plugin remove foxems.switchboard` | `omarchy plugin remove foxems.daybook` |

Removing a plugin leaves your [Switchboard pins](https://github.com/Foxems/omarchy-switchboard#restore) and [Daybook entries and backups](https://github.com/Foxems/omarchy-daybook#data-and-restore) in place.

<p align="center"><sub>By <a href="https://github.com/Foxems">Foxems</a> · Built for Omarchy 4.6.1 · English / Czech · <a href="https://github.com/Foxems/omarchy-themes">Browse my Omarchy Themes</a></sub></p>
