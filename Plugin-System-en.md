# Plugin System

[中文版](https://github.com/Tranlle/T-Orbit/wiki/Plugin-System)

Related pages:

- [Wiki Home](https://github.com/Tranlle/T-Orbit/wiki/Home-en)
- [Architecture](https://github.com/Tranlle/T-Orbit/wiki/Architecture-en)
- [Plugin Variable Management](https://github.com/Tranlle/T-Orbit/wiki/Plugin-Variable-Management-en)
- [Creating a Plugin](https://github.com/Tranlle/T-Orbit/wiki/Creating-a-Plugin-en)

## Plugin Identity

Plugin ids use reverse-domain style, for example:

- `torbit.settings`
- `torbit.monitor`
- `com.example.my-plugin`

Requirements:

- Lowercase
- At least two segments
- Dot-separated

## Core Contract

The base contract is `IPlugin`:

```csharp
public interface IPlugin : IAsyncDisposable
{
    PluginDescriptor Descriptor { get; }
    ValueTask InitializeAsync(PluginContext context, CancellationToken cancellationToken = default);
    ValueTask StartAsync(CancellationToken cancellationToken = default);
    ValueTask StopAsync(CancellationToken cancellationToken = default);
}
```

Common extension interfaces:

- `IVisualPlugin`: the plugin exposes a main page
- `IPluginViewProvider`: provides the view for the main page
- `IPluginHeaderActionsProvider`: provides header actions
- `IPluginPageHeaderProvider`: provides page-level context, metrics, and badges
- `IHomeReportPlugin`: contributes one or more home reports
- `IHomeReportProvider`: returns a single report definition
- `IPluginVariableReceiver`: receives injected plugin variables

## Recommended Base Class

Most plugins should inherit from `BasePlugin`:

- Provides `Context`
- Manages `State`
- Provides `CreateDescriptor<TPlugin>()`
- Exposes `IsInitialized`
- Provides a default `IPluginViewProvider` implementation path

`IsInitialized` is also used by the host to avoid resolving plugin UI during shutdown after a plugin has already been torn down.

## Lifecycle

Typical state flow:

```text
Discovered -> Loaded -> Running -> Stopping -> Loaded -> Unloaded
```

On failure, a plugin may enter:

```text
Faulted
```

## Two Integration Modes

### Built-in Plugins

Built-in plugins are registered directly in `App` and initialized by the host.

Typical examples:

- Settings
- Monitor
- Keymap

### Directory Plugins

Directory plugins are placed under:

`TOrbit.App/bin/<Configuration>/net10.0/plugins/<PluginName>/`

They are discovered and loaded at startup.

This mode is suitable for:

- Independent feature plugins
- External team plugins
- Low-coupling extensions

## Directory Plugin Loading Flow

1. Scan the plugin directory
2. Read manifests
3. Resolve dependency order
4. Create plugin instances
5. Call `InitializeAsync`
6. Start according to configuration
7. Register in the runtime catalog

Loading errors are aggregated into application diagnostics.

## Serialized Lifecycle Execution

All lifecycle execution for the same plugin is serialized through `IPluginExecutionGate`.

This covers:

- `Start`
- `Stop`
- `Restart`
- Stop and dispose during app shutdown

This prevents conflicts between runtime lifecycle operations and app shutdown.

## Host and Plugin Boundary

Plugins access host capabilities through `PluginContext`. They should not directly call into other plugins.

Typical host capabilities:

- Storage
- Encryption
- Variable services
- Theme services
- Dialog services

## Pages and Header Actions

If a plugin implements `IPluginViewProvider`, the host asks it for a main page when navigation switches to that plugin.

If a plugin implements `IPluginHeaderActionsProvider`, the host renders action buttons in the base page header.

If a plugin implements `IPluginPageHeaderProvider`, the host renders page context, metrics, and status badges in the header area.

The host caches plugin page views, but invalidates them when runtime state, error state, or enabled state changes require refresh.

## Home Report Extension

Plugins implementing `IHomeReportPlugin` can contribute report content to `torbit.home`.

Typical flow:

1. The plugin returns one or more `IHomeReportProvider` instances.
2. Providers generate `HomeReportDefinition` values.
3. The host registers them during the `HomeReports` startup step.
4. The home plugin reads the registry and renders the cards.

Recommended constraints:

- Keep `Id` stable
- Fill `SourcePluginId` correctly
- Make `ViewFactory` safe to recreate or reuse
- Avoid direct cross-plugin state access
