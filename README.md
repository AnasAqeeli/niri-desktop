# niri desktop

A keyboard-driven Wayland desktop configuration for [niri](https://github.com/YaLTeR/niri). The entry point loads input, layout, animations, window rules and shortcuts from `cfg/`.

Validate the configuration from the repository root with `niri validate -c config.kdl`. Back up your existing configuration before copying `config.kdl` and `cfg/` together into `~/.config/niri/`.

| Shortcut | Action |
| --- | --- |
| Mod+S | Launch Fuzzel |
| Ctrl+Alt+T | Open Alacritty |
| Mod+B | Open Brave |
| Mod+E | Open Thunar |
| Mod+Alt+L | Lock through Noctalia |

Review [the bindings](cfg/keybinds.kdl) before use. Lock, session and media shortcuts require a running Noctalia Shell with Quickshell's `qs` command. If you use another locker, replace and test the lock command first.
