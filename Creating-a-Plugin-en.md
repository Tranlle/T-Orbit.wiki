# Creating a Plugin

[中文版](https://github.com/Tranlle/T-Orbit/wiki/Creating-a-Plugin)

This page gives the shortest practical path to add a new plugin to T-Orbit.

Related pages:

- [Wiki Home](https://github.com/Tranlle/T-Orbit/wiki/Home-en)
- [Architecture](https://github.com/Tranlle/T-Orbit/wiki/Architecture-en)
- [Plugin System](https://github.com/Tranlle/T-Orbit/wiki/Plugin-System-en)
- [Plugin Variable Management](https://github.com/Tranlle/T-Orbit/wiki/Plugin-Variable-Management-en)

## 1. Create the Project

```bash
dotnet new classlib -n TOrbit.Plugin.MyPlugin -f net10.0
```

Add references:

```xml
<ItemGroup>
  <ProjectReference Include="..\\TOrbit.Plugin.Core\\TOrbit.Plugin.Core.csproj" />
  <ProjectReference Include="..\\TOrbit.Core\\TOrbit.Core.csproj" />
  <ProjectReference Include="..\\TOrbit.Designer\\TOrbit.Designer.csproj" />
</ItemGroup>
```

## 2. Declare Metadata

```csharp
public sealed class MyPluginMetadata : PluginBaseMetadata
{
    public static MyPluginMetadata Instance { get; } = new();

    public override string Id => "com.example.my-plugin";
    public override string Name => "My Plugin";
    public override string Version => "1.0.0";
    public override string Icon => "Star";
}
```

If the plugin needs configuration, continue with `VariableDefinitions`.

## 3. Implement a ViewModel

Keep business logic in the ViewModel instead of pushing it directly into the plugin class.

## 4. Implement a View

Prefer reusing controls from `TOrbit.Designer`, such as:

- `ToolPageLayout`
- `SectionCard`
- `FormField`
- `StatusBadge`

## 5. Implement the Plugin Class

```csharp
public sealed class MyPlugin : BasePlugin, IVisualPlugin
{
    private MyView? _view;
    private MyViewModel? _viewModel;

    public override PluginDescriptor Descriptor { get; } =
        CreateDescriptor<MyPlugin>(MyPluginMetadata.Instance);

    protected override ValueTask OnStartAsync(CancellationToken cancellationToken = default)
    {
        EnsureView();
        return ValueTask.CompletedTask;
    }

    public override Control GetMainView()
    {
        EnsureView();
        return _view!;
    }

    private void EnsureView()
    {
        if (_viewModel is not null)
            return;

        _viewModel = new MyViewModel();
        _view = new MyView { DataContext = _viewModel };
    }
}
```

## 6. Choose the Integration Mode

### Option A: Built-in Plugin

Register the plugin in `App` through DI and initialize it explicitly at startup.

Use this for platform-level plugins.

### Option B: Directory Plugin

Output the assembly into the host `plugins` directory:

```xml
<PropertyGroup>
  <AppendTargetFrameworkToOutputPath>false</AppendTargetFrameworkToOutputPath>
  <CopyLocalLockFileAssemblies>true</CopyLocalLockFileAssemblies>
  <OutputPath>../TOrbit.App/bin/$(Configuration)/net10.0/plugins/MyPlugin/</OutputPath>
</PropertyGroup>
```

Use this for independent extensions.

## 7. If the Plugin Needs Variables

Two common approaches:

- Read values actively through `IPluginVariableService`
- Implement `IPluginVariableReceiver` and receive injected values

## 8. If the Plugin Needs Header Actions

Implement `IPluginHeaderActionsProvider`:

```csharp
public IReadOnlyList<PluginHeaderAction> GetHeaderActions()
{
    return
    [
        new PluginHeaderAction("Refresh", _viewModel!.RefreshCommand, IsPrimary: true)
    ];
}
```

## 9. If the Plugin Needs a Page Summary Header

Implement `IPluginPageHeaderProvider`:

```csharp
public PluginPageHeaderModel? GetPageHeader()
{
    return new PluginPageHeaderModel
    {
        Context = "Latest sync completed successfully.",
        Metrics =
        [
            new PluginPageHeaderMetric { Label = "Tasks", Value = "12" }
        ],
        Badges =
        [
            new PluginPageHeaderBadge { Text = "Ready", Tone = PluginPageHeaderTone.Success }
        ]
    };
}
```

If header content changes at runtime, also raise `HeaderChanged` so the host refreshes the base header.

## 10. If the Plugin Needs Home Reports

Implement `IHomeReportPlugin`:

```csharp
public IEnumerable<IHomeReportProvider> GetHomeReports()
{
    yield return new MyReportProvider();
}
```

A report definition should at minimum contain:

- A stable `Id`
- A readable `Title`
- The source plugin id in `SourcePluginId`
- A `ViewFactory` used to create report content

## 11. Development Advice

- Keep `EnsureView()` lazy
- Clear cached views and ViewModels in `OnDisposeAsync()`
- Do not assume the plugin is always initialized
- Avoid direct plugin-to-plugin calls
- Prefer host services for shared capabilities
