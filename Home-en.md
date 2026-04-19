# T-Orbit Wiki

[中文版](https://github.com/Tranlle/T-Orbit/wiki/Home)

T-Orbit is a plugin-driven desktop tool host. This wiki explains the current architecture, plugin model, plugin variable system, theme customization, and plugin development workflow.

Related entries:

- [README](https://github.com/Tranlle/T-Orbit/blob/main/README.en.md)
- [Architecture](https://github.com/Tranlle/T-Orbit/wiki/Architecture-en)
- [Plugin System](https://github.com/Tranlle/T-Orbit/wiki/Plugin-System-en)
- [Plugin Variable Management](https://github.com/Tranlle/T-Orbit/wiki/Plugin-Variable-Management-en)
- [Theme Customization](https://github.com/Tranlle/T-Orbit/wiki/Theme-Customization-en)
- [Migration Plugin](https://github.com/Tranlle/T-Orbit/wiki/Migration-Plugin-en)
- [Creating a Plugin](https://github.com/Tranlle/T-Orbit/wiki/Creating-a-Plugin-en)

## Index

### Core Concepts

- [Architecture](https://github.com/Tranlle/T-Orbit/wiki/Architecture-en)
  Describes host layering, startup, shutdown, home report registration, diagnostics, and major service boundaries.
- [Plugin System](https://github.com/Tranlle/T-Orbit/wiki/Plugin-System-en)
  Describes plugin contracts, lifecycle, loading modes, directory plugin layout, home report extensions, and execution gates.

### Feature Topics

- [Plugin Variable Management](https://github.com/Tranlle/T-Orbit/wiki/Plugin-Variable-Management-en)
  Covers declaration, settings management, runtime injection, and plugin-level validation reminders.
- [Theme Customization](https://github.com/Tranlle/T-Orbit/wiki/Theme-Customization-en)
  Covers built-in palettes, external theme directories, and plugin theming guidance.
- [Migration Plugin](https://github.com/Tranlle/T-Orbit/wiki/Migration-Plugin-en)
  Covers the current EF Core migration plugin and its variable injection workflow.

### Development Guide

- [Creating a Plugin](https://github.com/Tranlle/T-Orbit/wiki/Creating-a-Plugin-en)
  The shortest practical path to add a new plugin to T-Orbit.

## Recommended Reading Order

1. Start with [Architecture](https://github.com/Tranlle/T-Orbit/wiki/Architecture-en).
2. Continue with [Plugin System](https://github.com/Tranlle/T-Orbit/wiki/Plugin-System-en).
3. Read [Plugin Variable Management](https://github.com/Tranlle/T-Orbit/wiki/Plugin-Variable-Management-en) if your plugin needs configuration.
4. Use [Creating a Plugin](https://github.com/Tranlle/T-Orbit/wiki/Creating-a-Plugin-en) when implementing a new plugin.

## Current Notes

- `torbit.home` is the built-in home plugin that aggregates built-in cards and plugin-provided reports.
- During startup, the host runs the `HomeReports` registration step after plugin discovery and variable injection.
- Plugins can extend the host through main pages, page headers, header actions, and home reports without hard-coding cross-plugin calls.
