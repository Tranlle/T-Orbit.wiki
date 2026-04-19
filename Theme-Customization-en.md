# Theme Customization

[中文版](https://github.com/Tranlle/T-Orbit/wiki/Theme-Customization)

Related pages:

- [Wiki Home](https://github.com/Tranlle/T-Orbit/wiki/Home-en)
- [Architecture](https://github.com/Tranlle/T-Orbit/wiki/Architecture-en)
- [Plugin System](https://github.com/Tranlle/T-Orbit/wiki/Plugin-System-en)

T-Orbit uses `TOrbit.Designer` to manage theme, palette, localization-aware labels, and reusable visual resources in a unified way.

## Theme Sources

The current theme sources are:

- Built-in palettes
- External JSON palettes from the `themes/` directory

## What Settings Supports

The settings page currently supports:

- Switching built-in palettes
- Switching external palettes
- Switching font options
- Configuring the theme directory

## Design Goals

- All plugins share the same design tokens
- Colors and fonts should be resolved through `DynamicResource` whenever possible
- Plugin pages should not re-implement host-level theme logic

## Plugin Development Guidance

- Reuse controls from the shared design system directly
- Prefer host theme resources for colors
- Avoid large hard-coded color blocks inside plugins
