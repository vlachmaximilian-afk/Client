# Handsome Client

A professional, production-grade Fabric client mod for Minecraft Java Edition 1.21.1 featuring cosmetic enhancements, quality-of-life improvements, performance optimizations, and a sleek animated GUI.

## Features

### HUD & Visual
- **Animated ClickGUI** with category sidebar, searchable module list, and glassmorphic design
- **HUD Editor** for drag-and-drop placement of HUD elements
- **Theme System** with pre-built dark, neon, and gold themes
- **Fullbright** – gamma adjustment for better visibility
- **Zoom** – smooth FOV interpolation
- **Customizable Crosshair**
- **Super Background Renderer** – cyberpunk-themed animated backdrop with floating blocks and neon particles

### HUD Elements
- FPS Counter
- CPS Counter (clicks per second)
- Keystrokes Display (WASD + mouse buttons)
- Coordinates Display (position + rotation)
- Armor Status (durability tracking)
- Potion Effects Display
- Waypoints System (client-side markers)

### Quality of Life
- **Sprint Toggle** – auto-sprint with hunger/sneak awareness
- **Toggle Sneak** – press once to toggle, no hold required
- **Chat Enhancements** – timestamps, click-to-copy, message filters
- **Screenshot Manager** – auto-naming and folder organization
- **Macro System** – keybind sequences for common actions
- **Profiles & Presets** – save/load complete configuration snapshots

### Performance
- **FPS Optimizer** – render distance tips and effect toggles
- **Entity Culling** – frustum-based rendering optimization
- **Particle Limiter** – caps particles per tick
- **Chunk Optimization** – client-side rendering tuning
- **Memory Monitor** – live heap usage visualization
- **Async Task Manager** – non-blocking file I/O and processing

### PvP Cosmetics (Visual Only – No Gameplay Modification)
- **Hit Color** – tinted entity outline on hit
- **Damage Particles** – custom burst effects
- **Reach Display** – show current reach distance (informational)
- **Combo Counter** – display consecutive hits landed
- **Target HUD** – styled entity name/health/armor display
- **Block Hit Animation Settings** – cosmetic animation toggle
- **Item Physics** – client-side dropped-item motion tweaks
- **1.8-style Animations** – legacy swing/damage animation curves
- **Ping Display** – current connection latency

## What This Client Does NOT Do

This is a **completely legitimate client**. It does NOT include, scaffold, or enable:

- ❌ **Combat Hacks**: KillAura, auto-aim, auto-clicker, aim-assist, reach extender
- ❌ **ESP / X-ray**: Hidden ore/player detection, chest/storage ESP
- ❌ **Movement Exploits**: Fly hacks, speed hacks, no-fall, velocity modification
- ❌ **Item Duplication**
- ❌ **Packet Manipulation**: Exploit payloads, anti-cheat bypasses, server-crashing code
- ❌ **Ban Evasion**: Alt managers, spoofing systems
- ❌ **Unfair Advantage Mechanics**: All modules are purely cosmetic or performance-based

Every PvP-cosmetic feature is carefully isolated and documented to prevent future contributors from converting them into gameplay exploits.

## Build Instructions

### Prerequisites
- **Java 21** (JDK 21+)
- **Gradle 8.x** (bundled via wrapper)
- **Cursor IDE** (or any Java IDE supporting Gradle)

### Setup

```bash
# Clone the repository
git clone https://github.com/vlachmaximilian-afk/Client.git
cd Client

# Ensure you have Java 21 set as your JAVA_HOME
export JAVA_HOME=/path/to/jdk21

# Build the mod
./gradlew build

# Run the Minecraft client with the mod loaded
./gradlew runClient
```

The Minecraft client window will launch with Handsome Client loaded. Press **Right Shift** to open the ClickGUI.

## Project Structure

```
src/main/java/com/handsomeclient/
├── HandsomeClient.java                 # Main entry point
├── api/                                 # Public Module/Feature API
│   ├── Module.java
│   ├── ModuleCategory.java
│   ├── Feature.java
│   └── PluginLoader.java
├── events/                              # Custom event bus
│   ├── EventBus.java
│   ├── Event.java
│   ├── EventPriority.java
│   ├── EventHandler.java
│   └── impl/
│       ├── TickEvent.java
│       ├── RenderEvent.java
│       ├── KeyInputEvent.java
│       └── ... (other event types)
├── modules/                             # Feature modules
│   ├── ModuleManager.java
│   ├── combatcosmetic/                 # PvP cosmetics (visual only)
│   ├── movementqol/                    # Movement QoL
│   ├── visual/                         # Visual enhancements
│   ├── hud/                            # HUD elements
│   ├── chat/                           # Chat features
│   ├── utility/                        # Utility modules
│   └── performance/                    # Performance optimizations
├── hud/                                 # HUD management
│   ├── HudManager.java
│   ├── HudElement.java
│   └── elements/
├── gui/                                 # GUI system
│   ├── clickgui/
│   │   ├── ClickGuiScreen.java
│   │   ├── CategoryPanel.java
│   │   ├── ModuleListPanel.java
│   │   ├── SettingWidget.java
│   │   ├── DraggableWindow.java
│   │   └── background/SuperBackgroundRenderer.java
│   ├── hudeditor/HudEditorScreen.java
│   ├── components/
│   └── theme/ThemeManager.java
├── render/                              # Rendering utilities
│   ├── RenderUtil.java
│   ├── ShaderManager.java
│   ├── AnimationUtil.java
│   └── ParticleRenderer.java
├── config/                              # Configuration management
│   ├── ConfigManager.java
│   ├── ClientConfig.java
│   ├── KeybindManager.java
│   └── ProfileManager.java
├── commands/                            # Client-side commands
│   ├── CommandRegistry.java
│   └── impl/
├── util/                                # Utilities
│   ├── Logger.java
│   ├── CrashHandler.java
│   ├── Profiler.java
│   ├── MathUtil.java
│   ├── ColorUtil.java
│   └── FileUtil.java
├── mixin/                               # Mixin injection points
│   └── client/
└── themes/                              # Example theme files
    ├── default_dark.json
    ├── neon_synth.json
    └── gold_prestige.json
```

## Adding a New Module

1. Create a class extending `Module` in the appropriate category package:

```java
package com.handsomeclient.modules.visual;

import com.handsomeclient.api.Module;
import com.handsomeclient.api.ModuleCategory;

public class MyFeatureModule extends Module {
    public MyFeatureModule() {
        super(
            "My Feature",
            ModuleCategory.VISUAL,
            "F8",  // default keybind
            "Description of my feature"
        );
    }

    @Override
    public void onEnable() {
        // Initialization
    }

    @Override
    public void onDisable() {
        // Cleanup
    }

    @Override
    public void onTick() {
        // Called every game tick
    }

    @Override
    public void onRender(float partialTick) {
        // Called every render frame
    }
}
```

2. Register in `ModuleManager.java`:

```java
registerModule(new MyFeatureModule());
```

## Adding a New Theme

1. Create a JSON file in `src/main/resources/assets/handsomeclient/themes/`:

```json
{
  "name": "My Theme",
  "primary_accent": "#FF6B9D",
  "secondary_accent": "#C06C84",
  "background_tint": "#6A4C93",
  "glass_opacity": 0.85,
  "blur_radius": 8,
  "corner_radius": 12,
  "font": "minecraft:default"
}
```

2. Load in `ThemeManager.java`:

```java
themeManager.loadTheme("my_theme");
```

## Configuration

All mod settings are stored in `.minecraft/config/handsomeclient/`. Configs are automatically saved when modified and support:

- **Module state** (enabled/disabled)
- **Module keybinds**
- **Module settings** (sliders, toggles, colors)
- **HUD element positions and scales**
- **Theme selection**
- **Profile snapshots**

## Commands

Client-side commands (prefix: `.`):

- `.help` – List all available commands
- `.toggle <module>` – Enable/disable a module
- `.theme <name>` – Switch to a theme
- `.profile save <name>` – Save current config
- `.profile load <name>` – Load a profile

## Keybinds

- **Right Shift** – Open ClickGUI (configurable)
- **H** – Open HUD Editor (configurable)
- **Printscreen** – Take screenshot (configurable)

All keybinds can be customized in the ClickGUI settings.

## Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Follow the coding standards in the codebase
4. Ensure all modules respect Section 0 restrictions (no gameplay exploits)
5. Add appropriate Javadoc and comments
6. Test thoroughly with `./gradlew runClient`
7. Submit a pull request

### Coding Standards

- Use Java 21 features (records, switch expressions, sealed interfaces) where appropriate
- Externalize user-facing strings to `en_us.json`
- Avoid blocking the render thread; use `AsyncTaskManager` for heavy work
- Add defensive try/catch blocks around all Mixin injection points
- Document PvP-cosmetic modules with clear "cosmetic only" comments
- Keep modules focused; delegate shared logic to util helpers

## License

MIT License – See LICENSE file for details.

## Disclaimer

**This is a cosmetic and quality-of-life client only.** It is designed for single-player, private servers, and legitimately-hosted multiplayer environments. Use responsibly and in accordance with the Minecraft End User License Agreement and individual server rules.
