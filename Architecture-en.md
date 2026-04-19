# Architecture

[中文版](https://github.com/Tranlle/T-Orbit/wiki/Architecture)

Related pages:

- [Wiki Home](https://github.com/Tranlle/T-Orbit/wiki/Home-en)
- [Plugin System](https://github.com/Tranlle/T-Orbit/wiki/Plugin-System-en)
- [Plugin Variable Management](https://github.com/Tranlle/T-Orbit/wiki/Plugin-Variable-Management-en)
- [Creating a Plugin](https://github.com/Tranlle/T-Orbit/wiki/Creating-a-Plugin-en)

## Layers

```text
TOrbit.App
  |- Host entry, main window, navigation, startup, shutdown
TOrbit.Core
  |- Plugin catalog, lifecycle, variables, shortcuts, storage, diagnostics
TOrbit.Designer
  |- Design system, theme, localization, reusable controls
TOrbit.Plugin.Core
  |- Plugin contracts, metadata, base classes
TOrbit.Plugin.*
  |- Concrete plugin implementations
```

Dependencies should flow downward through contracts. Concrete plugins should not become upstream dependencies of the host.

## Startup Flow

Startup is split into two phases instead of blocking `App.OnFrameworkInitializationCompleted` with all work:

1. Build the service provider and create the shell window.
2. Run warmup tasks asynchronously through `AppStartupCoordinator`.

Warmup includes:

- Built-in plugin registration
- External plugin discovery and loading
- Plugin variable injection
- Shortcut override loading
- Home report registration

This keeps the initial UI responsive.

## Shutdown Flow

`AppShutdownCoordinator` performs shutdown in a unified way:

- Walk registered plugins in reverse order
- Stop plugins
- Dispose plugins
- Dispose the host container last

Shutdown reuses the same per-plugin execution gates used by normal lifecycle operations, so app shutdown does not race with `Start`, `Stop`, or `Restart`.

## Plugin Lifecycle

The current lifecycle revolves around these states:

- `Discovered`
- `Loaded`
- `Running`
- `Stopping`
- `Faulted`
- `Unloaded`

`PluginLifecycleService` handles normal start and stop operations. A plugin execution gate ensures that lifecycle work for the same plugin is serialized.

## Key Services

### `IPluginCatalogService`

- Stores the runtime plugin registry
- Resolves plugins by id
- Returns the current enabled plugins

### `IPluginLifecycleService`

- Starts, stops, and restarts plugins
- Tracks errors and updates runtime state

### `IPluginExecutionGate`

- Provides a dedicated serialized execution path for each plugin
- Shared by lifecycle operations and coordinated shutdown

### `IPluginDiscoveryService`

- Scans plugin directories
- Reads manifests
- Resolves loading order
- Aggregates discovery and load failures

### `IPluginVariableService`

- Persists plugin variables
- Injects variables into plugins
- Resolves fallback values from defaults

### `IPluginValidationStatusService`

- Tracks plugin-level variable validation state
- Publishes validation results from settings
- Feeds reminder tips in the host header

### `IHomeReportRegistry`

- Stores currently displayable home report definitions
- Rebuilds and removes reports by source plugin
- Provides aggregated home content to the home plugin

### `IHomeReportRegistrationService`

- Watches plugin availability changes
- Collects reports from `IHomeReportPlugin`
- Keeps only reports from enabled and displayable plugins

### `IAppDiagnosticsService`

- Collects errors and warnings from startup, discovery, migration, and shutdown
- Exposes them to the monitor experience

## Storage

The host currently uses SQLite for shared persistence:

`%APPDATA%/T-Orbit/t-orbit.db`

Main stored data:

- App preferences
- Key bindings
- Plugin variables

## Home Report Pipeline

The home page is not a hard-coded static welcome page. It is an aggregation entry:

1. Startup completes plugin discovery, variable injection, and shortcut loading.
2. `IHomeReportRegistrationService` scans enabled plugins.
3. Plugins implementing `IHomeReportPlugin` provide one or more `IHomeReportProvider` instances.
4. `IHomeReportRegistry` aggregates `HomeReportDefinition` values.
5. `torbit.home` groups and renders the final home content.

## UI State Synchronization

`MainViewModel` coordinates:

- Navigation item construction
- Current plugin page cache
- Current header actions
- Plugin-level variable reminder tips

Before resolving a page or header action, the host checks whether the plugin is still initialized. This avoids late UI access against already-disposed plugins.

Plugins can also provide a page header summary through `IPluginPageHeaderProvider`, including:

- Context text
- Metrics
- Status badges

## Current Improvement Targets

- Reduce whole-list rebuilds by narrowing navigation invalidation scope
- Add clearer warmup feedback during startup
- Improve diagnostics filtering and cleanup strategies
- Move more derived UI state into read-only state models instead of ViewModel-local inference
