# MiniDock

A lightweight, native dock and Start menu for **Windows 10**. Built in plain C# / WinForms, no dependencies, around 25 MB of RAM. It was made as a lean replacement for heavier shell customizers, with gaming in mind.

> Windows 10 only. Windows 11 is not a target and is untested.

## Features

- **Dock** with running apps, pinning, previews, tray icons, notifications, calendar and media controls
- **Multi-monitor:** one dock per screen, each with its own position (bottom, top, left or right) and its own lock
- **Start menu** with Windows-style search (apps, settings, system tools, indexed files) and a fast All Apps list
- **Game mode** with floating widgets: FPS, GPU, CPU, RAM, ping, digital clock, disks
- **Themes:** glass, tints and frosted panels
- **Mouse cursor themes** with live previews, custom colors, glow and size
- **Per-app volume mixer**
- **Alt+Tab replacement** with several styles (Rolodex, Flip 3D, Cascade, Cover Flow, Carousel)
- **Window snapping and arranging**, virtual desktop controls
- **PrintScreen** screenshots (screen, active window or selected area)
- Built-in **Documentation** window (right-click the dock or gear menu > Documentation)

## Requirements

- Windows 10 (64-bit recommended)
- .NET Framework 4.x (already included with Windows 10)
- No SDK, Visual Studio or NuGet needed: the build uses the `csc.exe` compiler that ships with Windows

## Build and run

1. Download or clone this repository and keep all files in one folder.
2. Double-click **`Porneste.bat`**.
   - It closes any running MiniDock, compiles the sources into `MiniDock.exe`, and starts it.
   - If the build fails it prints `BUILD ERROR` and waits, so you can read the message.
3. After the first build you can start `MiniDock.exe` directly.

To rebuild after changing the code, run `Porneste.bat` again.

## Using it

- **Right-click the dock** (or use the gear button) to open the main menu: Modules, Documentation, Themes, Taskbar position, Lock taskbar, Widgets and more.
- **Taskbar position:** menu > Taskbar position > pick a screen > Bottom / Top / Left / Right.
- **Lock taskbar:** menu > Lock taskbar. With several screens you can lock each one separately.
- **Game mode:** open the game-controller button in the dock to toggle it. Widgets stay visible by default.
- **Widgets:** menu > Widgets. CPU, GPU, RAM, FPS, Ping and Digital clock are under *Monitors*.
- **Mouse cursors:** Widgets > Mouse cursors. Pick a theme from the preview list.
- **Documentation:** menu > Documentation explains every feature in detail.

## If something goes wrong

Run **`Readu-taskbarul.bat`**. It force-closes MiniDock and restarts it with `--restore`, which brings the normal Windows taskbar back.

To exit normally, use the menu, or run `MiniDock.exe --quit`.

## Settings

Settings are stored per user on your PC. Per-screen options are tied to the monitor's Windows device name, so they can move to another screen if Windows renumbers your displays.

## Project layout

| File | What it does |
|---|---|
| `Program.cs`, `Core.cs` | Entry point, config, shared helpers |
| `Dock.cs` | The dock itself and its menus |
| `Menu.cs`, `Find.cs` | Start menu and search |
| `Widgets.cs`, `Stats.cs` | Monitor widgets |
| `Cursors.cs` | Cursor themes |
| `Mixer.cs`, `Sound.cs` | Audio |
| `Switcher*.cs` | Alt+Tab styles |
| `Arrange.cs` | Snapping and arranging |
| `Docs.cs` | In-app documentation |

## License

Add a license of your choice (for example MIT) before publishing.
<img width="1621" height="135" alt="image" src="https://github.com/user-attachments/assets/cfec997e-ac1d-4597-ae24-f3597a1f869d" />

