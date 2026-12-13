# Neptune Client

A client-side **Minecraft 1.8.9 Forge** mod with a configurable HUD, graphics options, and a click GUI. The GUI keeps modules in collapsible categories on one page, with editable keybinds next to each module.

## Install

1. Use Minecraft **1.8.9** with Forge **11.15.1.2318**.
2. Put `NeptuneClient-1.2.0-stabilized.jar` from the [v1.2.0 prerelease](https://github.com/Cxphr/neptune-client/releases/tag/v1.2.0) in your instance's `mods` folder.
3. Start Minecraft and press **Right Shift** to open Neptune.

## Features

| Area | What you can change |
| --- | --- |
| HUD | Coordinates, FPS, clock, ping, keystrokes and CPS, armor, and a vertical health bar |
| Graphics | Smooth zoom, crosshair, block outlines, dropped-item animations, and motion blur |
| Window and GUI | Windowed, borderless, or fullscreen mode; compact or card layout; theme colors and inline keybinds |
| Chat | Timestamps and optional AutoGG |

The config is saved at `config/neptune.json`. Check your server's mod rules before enabling modules on multiplayer servers. Neptune does not use Lunar Client code, assets, or branding.

## Build from source

Use **JDK 8** and **Gradle 4.10.3**. The build uses ForgeGradle 2.1 and MCP `stable_20`.

```sh
gradle clean build
```

The build output is `build/libs/neptune-client-1.2.0.jar`. Use a clean build after large changes; the old toolchain can otherwise miss package-private classes.

## Documentation

- [Architecture](docs/ARCHITECTURE.md): the event flow, module lifecycle, config, and GUI.
- [Verification notes](docs/VERIFY.md): checks for the included features.
