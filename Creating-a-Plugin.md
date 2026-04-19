# Creating a Plugin

[English Version](https://github.com/Tranlle/T-Orbit/wiki/Creating-a-Plugin-en)

本文给出一个接入新插件的最短路径。

相关文档：

- [Wiki Home](https://github.com/Tranlle/T-Orbit/wiki/Home)
- [Architecture](https://github.com/Tranlle/T-Orbit/wiki/Architecture)
- [Plugin System](https://github.com/Tranlle/T-Orbit/wiki/Plugin-System)
- [Plugin Variable Management](https://github.com/Tranlle/T-Orbit/wiki/Plugin-Variable-Management)

## 1. 创建项目

```bash
dotnet new classlib -n TOrbit.Plugin.MyPlugin -f net10.0
```

添加引用：

```xml
<ItemGroup>
  <ProjectReference Include="..\\TOrbit.Plugin.Core\\TOrbit.Plugin.Core.csproj" />
  <ProjectReference Include="..\\TOrbit.Core\\TOrbit.Core.csproj" />
  <ProjectReference Include="..\\TOrbit.Designer\\TOrbit.Designer.csproj" />
</ItemGroup>
```

## 2. 声明元数据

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

如果插件需要变量，可继续声明 `VariableDefinitions`。

## 3. 实现 ViewModel

推荐把业务逻辑放到 ViewModel，不直接塞进插件类。

## 4. 实现 View

推荐沿用 `TOrbit.Designer` 中的布局控件，例如：

- `ToolPageLayout`
- `SectionCard`
- `FormField`
- `StatusBadge`

## 5. 实现插件类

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

## 6. 选择接入方式

### 方式 A：内置插件

在 `App` 中注册到 DI，并在启动时显式初始化。

适合平台级插件。

### 方式 B：目录插件

配置输出目录到宿主 `plugins` 目录：

```xml
<PropertyGroup>
  <AppendTargetFrameworkToOutputPath>false</AppendTargetFrameworkToOutputPath>
  <CopyLocalLockFileAssemblies>true</CopyLocalLockFileAssemblies>
  <OutputPath>../TOrbit.App/bin/$(Configuration)/net10.0/plugins/MyPlugin/</OutputPath>
</PropertyGroup>
```

适合独立扩展插件。

## 7. 如果需要变量

两种常见方式：

- 在插件里主动通过 `IPluginVariableService` 读取
- 实现 `IPluginVariableReceiver` 接收注入

## 8. 如果需要头部按钮

实现 `IPluginHeaderActionsProvider`：

```csharp
public IReadOnlyList<PluginHeaderAction> GetHeaderActions()
{
    return
    [
        new PluginHeaderAction("刷新", _viewModel!.RefreshCommand, IsPrimary: true)
    ];
}
```

## 9. 如果需要页头摘要

实现 `IPluginPageHeaderProvider`：

```csharp
public PluginPageHeaderModel? GetPageHeader()
{
    return new PluginPageHeaderModel
    {
        Context = "最近一次同步成功",
        Metrics =
        [
            new PluginPageHeaderMetric { Label = "任务数", Value = "12" }
        ],
        Badges =
        [
            new PluginPageHeaderBadge { Text = "Ready", Tone = PluginPageHeaderTone.Success }
        ]
    };
}
```

当页头内容会变化时，同时触发 `HeaderChanged` 事件，让宿主刷新头部区域。

## 10. 如果需要首页报表

实现 `IHomeReportPlugin`：

```csharp
public IEnumerable<IHomeReportProvider> GetHomeReports()
{
    yield return new MyReportProvider();
}
```

报表定义至少应包含：

- 稳定的 `Id`
- 可读的 `Title`
- 来源插件 `SourcePluginId`
- 用于渲染内容的 `ViewFactory`

## 11. 开发建议

- 把 `EnsureView()` 做成惰性初始化
- 在 `OnDisposeAsync()` 中清理缓存视图和 ViewModel
- 不要假设插件始终处于已初始化状态
- 不要在插件之间直接相互调用
- 尽量通过宿主服务获取公共能力
