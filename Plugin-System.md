# Plugin System

[English Version](https://github.com/Tranlle/T-Orbit/wiki/Plugin-System-en)

相关文档：

- [Wiki Home](https://github.com/Tranlle/T-Orbit/wiki/Home)
- [Architecture](https://github.com/Tranlle/T-Orbit/wiki/Architecture)
- [Plugin Variable Management](https://github.com/Tranlle/T-Orbit/wiki/Plugin-Variable-Management)
- [Creating a Plugin](https://github.com/Tranlle/T-Orbit/wiki/Creating-a-Plugin)

## 插件标识

插件 Id 使用反向域名风格，例如：

- `torbit.settings`
- `torbit.monitor`
- `com.example.my-plugin`

要求：

- 小写
- 至少两段
- 使用 `.` 分隔

## 插件契约

核心契约是 `IPlugin`：

```csharp
public interface IPlugin : IAsyncDisposable
{
    PluginDescriptor Descriptor { get; }
    ValueTask InitializeAsync(PluginContext context, CancellationToken cancellationToken = default);
    ValueTask StartAsync(CancellationToken cancellationToken = default);
    ValueTask StopAsync(CancellationToken cancellationToken = default);
}
```

常见扩展接口：

- `IVisualPlugin`
  表示插件有主页面

- `IPluginViewProvider`
  提供插件主视图

- `IPluginHeaderActionsProvider`
  提供页面头部动作按钮

- `IPluginPageHeaderProvider`
  提供页面头部上下文、指标和徽标

- `IHomeReportPlugin`
  向首页注册一个或多个报表

- `IHomeReportProvider`
  返回单个报表定义

- `IPluginVariableReceiver`
  接收宿主注入的变量

## 推荐基类

大多数插件直接继承 `BasePlugin`：

- 提供 `Context`
- 管理 `State`
- 提供 `CreateDescriptor<TPlugin>()`
- 暴露 `IsInitialized`
- 默认实现 `IPluginViewProvider`

`IsInitialized` 目前也被宿主用于避免在关闭阶段继续拉起已释放插件的页面。

## 生命周期

典型流转：

```text
Discovered -> Loaded -> Running -> Stopping -> Loaded -> Unloaded
```

异常时可能进入：

```text
Faulted
```

## 两种插件接入方式

### 内置插件

由宿主在 `App` 中注册并初始化。

适合：

- 设置页
- 监控页
- 快捷键页

### 目录插件

放在：

`TOrbit.App/bin/<Configuration>/net10.0/plugins/<PluginName>/`

启动时由发现服务加载。

适合：

- 独立功能插件
- 外部团队插件
- 低耦合扩展能力

## 目录插件加载流程

1. 扫描插件目录
2. 读取清单
3. 解析依赖顺序
4. 创建插件实例
5. 调用 `InitializeAsync`
6. 按配置决定是否启动
7. 注册到插件目录

加载错误会被记录到应用诊断。

## 生命周期串行化

当前实现里，同一插件的执行由 `IPluginExecutionGate` 串行化。

覆盖范围：

- `Start`
- `Stop`
- `Restart`
- 应用关闭时的停止与释放

这解决了一个关键问题：插件在重启过程中，应用关闭不再和它并发争抢同一个实例。

## 宿主与插件的边界

插件通过 `PluginContext` 获取宿主能力，不应直接跨插件调用。

常见宿主能力：

- 存储
- 加密
- 变量服务
- 主题服务
- 对话框服务

## 页面与头部动作

如果插件实现 `IPluginViewProvider`，宿主会在导航切换时请求页面视图。

如果插件实现 `IPluginHeaderActionsProvider`，宿主会在页面头部右侧展示动作按钮。

如果插件实现 `IPluginPageHeaderProvider`，宿主会在标题区域展示上下文、指标和状态徽标。

当前宿主会缓存插件页面视图，但在插件状态变化、错误变化、启用状态变化时会做必要失效。

## 首页报表扩展

如果插件实现 `IHomeReportPlugin`，可以为 `torbit.home` 首页提供报表内容。

典型过程：

1. 插件返回一个或多个 `IHomeReportProvider`
2. Provider 生成 `HomeReportDefinition`
3. 宿主在 `HomeReports` 启动步骤中完成注册
4. 首页插件读取注册表并渲染报表卡片

约束建议：

- 报表定义的 `Id` 要稳定
- `SourcePluginId` 应填写来源插件 Id
- `ViewFactory` 应返回可重复创建或安全复用的视图
- 禁止跨插件直接访问别的插件内部状态
