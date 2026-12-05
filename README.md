# Recurve bar widget

A bar widget for [Recurve](https://github.com/b8z-io/recurve), the system-wide
parametric room correction for PipeWire.

![The widget in the bar](preview.png)

The icon tells you what the audio path is doing:

| Icon | Meaning |
| --- | --- |
| **Green** | correction is live |
| **Amber** | routed through Recurve, but bypassed |
| Normal | engine loaded, hardware output is direct |
| Dim | Recurve's PipeWire sink is not loaded |

- **Left click** opens or focuses the Recurve window.
- **Right click** switches between corrected and direct output, remembering the
  hardware sink you came from.
- **Middle click** opens an output picker: choose any hardware output (USB DAC,
  speakers, HDMI, Bluetooth) for Recurve to feed. The current one is ticked.

## Requirements

- [Recurve](https://github.com/b8z-io/recurve) installed and its
  `recurve-engine.service` running. The widget reads the live sink and
  `~/.config/recurve/state.json`; without Recurve it still installs, but stays
  dim and does nothing.
- Omarchy's shell (`omarchy-shell`), `pipewire-pulse` (`pactl`), `pw-link`
  and `hyprctl` for focusing the app window.

The widget bundles its own routing helper at `bin/recurve-output`, so nothing
needs to be installed on `PATH`. It also uses the helper installed by the
Recurve app (`/usr/bin/recurve-output`) when present. It runs no network code.
Its only side effect is moving the default output or Recurve's output link.

## Install

```sh
omarchy plugin add https://github.com/b8z-io/recurve-bar --enable
```

Or add it and place it yourself:

```sh
omarchy plugin add https://github.com/b8z-io/recurve-bar
omarchy plugin enable b8z-io.recurve --section right
```

It normally sits just before the volume widget:

```sh
omarchy bar move b8z-io.recurve --before omarchy.audio
```

## Remove

```sh
omarchy plugin disable b8z-io.recurve
omarchy plugin remove b8z-io.recurve
```

That removes only the widget. The Recurve app, its service and your presets
stay where they are; see the
[Recurve removal notes](https://github.com/b8z-io/recurve#removal) to take
those out too.

## Licence

MIT. See [LICENSE](LICENSE).
