# 架构概览

## 分层结构

T-Orbit 按照从底到顶的依赖方向组织成五层，每层只能向下依赖：

```
┌─────────────────────────────────────────────────────┐
│                   Plugin.*                          │  具体插件实现层
│  (Settings / KeyMap / PluginManager / Migration / 自定义...)  │
├─────────────────────────────────────────────────────┤
│                   Designer                          │  统一设计系统层
│      (主题 · 控件 · 对话框 · 布局 · 调色板)           │
├────────────────────┬────────────────────────────────┤
│        Core        │        Plugin.Core              │  宿主服务层 / 插件契约层
│  (插件目录·偏好·    │  (IPlugin · BasePlugin ·       │
│   变量存储·Shell)   │   PluginDescriptor · 模型)     │
├────────────────────┴────────────────────────────────┤
│                     App                             │  宿主入口层
│          (DI配置 · 插件注册 · 主窗口)                │
└─────────────────────────────────────────────────────┘
```

---

## 各模块职责

### `TOrbit.App`

桌面宿主入口。

- 初始化 Avalonia 应用与 DI 容器
- 配置 `IServiceCollection`：注册 Core 服务、Designer 服务、内置插件单例
- 同步启动内置插件（`KeyMapPlugin`、`MonitorPlugin`、`SettingsPlugin`）
- 调用 `IPluginDiscoveryService.LoadAsync` 扫描外部插件目录
- 创建主窗口 `MainWindow`

关键文件：`App.axaml.cs` · `ViewModels/MainViewModel.cs`

---

### `TOrbit.Core`

宿主共享服务层，所有插件通过 `PluginContext.GetTool<T>()` 或 `PluginContext.Services` 访问这些服务。

| 服务 | 接口 | 职责 |
|---|---|---|
| 插件目录 | `IPluginCatalogService` | 注册、查询已加载插件；O(1) Id 索引；检测重复 ID 与命名规范 |
| 插件发现 | `IPluginDiscoveryService` | 扫描目录、反射实例化、调用生命周期 |
| 存储服务 | `IStorageService` | SQLite KV 存储，支持作用域隔离、加密标记、批量写入、write-through 缓存 |
| 应用偏好 | `IAppPreferencesService` | 读写 `torbit.app` 作用域下的应用级偏好 |
| 插件变量 | `IPluginVariableService` | 读写 `vars:{pluginId}` 作用域；回退到元数据默认值；支持批量注入 |
| 快捷键 | `IKeyMapService` | 注册/分发快捷键；O(1) 按键索引；持久化用户覆盖 |
| Shell | `IAppShellService` | 暴露宿主名称、工作区路径等 Shell 信息 |

**持久化**

所有数据统一存储于 `%APPDATA%/T-Orbit/t-orbit.db`（SQLite，WAL 模式）：

| 表 | 内容 |
|---|---|
| `kv_store` | 通用 KV，按 `scope` 隔离（应用偏好、插件变量、插件运行时 KV） |
| `keymap_bindings` | 用户自定义快捷键覆盖 |

作用域命名规范：

| 用途 | scope |
|---|---|
| 应用偏好 | `torbit.app` |
| 插件变量 | `vars:{pluginId}` |
| 插件运行时 KV | `kv:{pluginId}` |

---

### `TOrbit.Designer`

统一 UI 设计系统，所有插件共用同一套视觉规范。

**主题系统**
- `IThemeService`：切换深色/浅色、调色板、字体
- `BuiltInThemePaletteProvider`：内置调色板（Tranbok Dark / Light、Emerald Dark、Violet Dark）
- `JsonThemePaletteProvider`：从 `themes/*.json` 加载自定义调色板
- `ThemePaletteRegistry`：统一注册表
- `ThemePalette` 模型包含 `SurfaceHoverBrush`、`BorderHoverBrush` 等悬停态色彩令牌，切换调色板时由 `ThemeService.ApplyPalette()` 一并写入应用级 `DynamicResource`

**设计语言**

全窗口沉浸布局（无外边距浮动卡片），Obsidian 深色背景（`#09090D`）+ 蓝紫强调色（`#7B6FFF`）。所有设计令牌以 `TOrbitXxx` 前缀命名（如 `TOrbitAccentBrush`、`TOrbitSurfaceHoverBrush`），通过 `DynamicResource` 在运行时热更新。

**通用控件库**

| 控件 | 用途 |
|---|---|
| `ToolPageLayout` | 插件页面的标准三区布局（Header / Body / Footer） |
| `SectionCard` | 带标题、描述的内容卡片 |
| `SectionHeader` | 独立区块标题与描述 |
| `ActionBar` | 状态信息 + 操作按钮的横向工具栏 |
| `CardTextEditor` | 带标题头部的文本编辑卡片 |
| `FormField` | 统一的表单字段容器（Label + 描述 + 输入控件） |
| `SplitWorkspace` | 左右分栏布局 |
| `EmptyState` | 空状态占位 |
| `LogViewer` | 日志输出视图（标题行 + 滚动日志区） |
| `StatusBadge` | 状态标签徽章 |
| `PluginCard` | 插件展示卡片 |
| `SelectableListCardItem` | 可选中的列表项（含左侧强调条选中态） |

**对话框服务** (`IDesignerDialogService`)
- `ShowConfirmAsync` — 确认对话框
- `ShowPromptAsync` — 输入对话框
- `ShowSheetAsync` — 自定义内容 Sheet

---

### `TOrbit.Plugin.Core`

插件契约层，是插件与宿主之间的唯一约定边界。

**核心接口**

```csharp
public interface IPlugin : IAsyncDisposable
{
    PluginDescriptor Descriptor { get; }
    ValueTask InitializeAsync(PluginContext context, CancellationToken ct = default);
    ValueTask StartAsync(CancellationToken ct = default);
    ValueTask StopAsync(CancellationToken ct = default);
}

// 插件提供 Avalonia Control 主视图
public interface IPluginViewProvider
{
    object GetMainView();
}

// 插件提供页头动作按钮
public interface IPluginHeaderActionsProvider
{
    IReadOnlyList<PluginHeaderAction> GetHeaderActions();
}
```

**生命周期状态机**

```
Discovered → Loaded → Running → Stopping → Loaded
                                           ↓
                                        Unloaded
```

| 状态 | 触发时机 |
|---|---|
| `Discovered` | 实例创建后 |
| `Loaded` | `InitializeAsync` 完成后 |
| `Running` | `StartAsync` 完成后 |
| `Stopping` | `StopAsync` 执行中 |
| `Unloaded` | `DisposeAsync` 完成后 |

**插件上下文**

`PluginContext` 在 `InitializeAsync` 时注入，携带：
- `PluginId` — 当前插件 ID
- `BaseDirectory` — 插件所在目录
- `Services` — DI 容器（`IServiceProvider`）
- `HostEnvironment` — 宿主版本、平台、API 版本
- `IsolationMode` — 加载隔离策略
- `Properties` — 宿主传入的扩展属性

通过 `GetTool<T>()` 获取宿主提供的能力（加密、存储等），是访问宿主服务的推荐方式。

---

## 数据流示意

```
用户启动应用
    │
    ▼
App.OnFrameworkInitializationCompleted()
    │  ├─ ConfigureServices()       注册所有 DI 服务
    │  ├─ RegisterBuiltInPlugins()  初始化内置插件（KeyMap / PluginManager / Settings）
    │  ├─ DiscoveryService.Load()   扫描外部插件目录
    │  ├─ VariableService.InjectAll() 将变量推送至各插件
    │  └─ KeyMapService.Load()      加载用户快捷键覆盖
    │
    ▼
MainWindow 加载 → MainViewModel
    │  └─ IPluginCatalogService.Plugins  绑定侧边导航
    │
    ▼
用户切换插件
    │  └─ MainViewModel.ActiveNavigation 变化
    │       └─ IPluginViewProvider.GetMainView()  渲染插件内容（View 缓存复用）
    │
    ▼
插件通过 PluginContext 访问宿主能力
    ├─ GetTool<IPluginStorageTool>()   KV 存储（kv:{pluginId} 作用域隔离）
    ├─ GetTool<IPluginEncryptionTool>() 加密/解密
    ├─ Services.GetService<IPluginVariableService>()  读取环境变量
    ├─ Services.GetService<IThemeService>()           访问主题
    └─ Services.GetService<IDesignerDialogService>()  弹出对话框
```

---

## 设计原则

- **宿主不感知具体插件**：`App` 只知道 `IPlugin` 接口，不引用任何具体插件类
- **插件间完全隔离**：插件之间不应直接相互引用，共享能力通过 `Core` 服务传递
- **存储按作用域隔离**：每个插件的 KV 数据限定在自身 scope，无法越界读写
- **早失败**：插件 ID 格式错误、ID 重复均在注册阶段抛出异常，不会等到运行时才暴露
- **设计系统集中**：所有 UI 规范在 `Designer` 层统一定义，插件只消费不重新实现
- **热路径缓存**：KV 读操作优先命中内存缓存；快捷键分发 O(1) 索引；View 切换缓存复用
