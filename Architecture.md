# Architecture

[English Version](https://github.com/Tranlle/T-Orbit/wiki/Architecture-en)

相关文档：

- [Wiki Home](https://github.com/Tranlle/T-Orbit/wiki/Home)
- [Plugin System](https://github.com/Tranlle/T-Orbit/wiki/Plugin-System)
- [Plugin Variable Management](https://github.com/Tranlle/T-Orbit/wiki/Plugin-Variable-Management)
- [Creating a Plugin](https://github.com/Tranlle/T-Orbit/wiki/Creating-a-Plugin)

## 分层

T-Orbit 当前可按以下层次理解：

```text
TOrbit.App
  └─ 宿主入口、主窗口、导航、启动与退出协调

TOrbit.Core
  └─ 插件目录、生命周期、变量、快捷键、存储、诊断

TOrbit.Designer
  └─ 设计系统、主题、复用控件

TOrbit.Plugin.Core
  └─ 插件契约、基础模型、插件基类

TOrbit.Plugin.*
  └─ 具体插件实现
```

依赖方向保持为“上层依赖下层契约，不反向依赖具体插件”。

## 启动流程

当前启动不是在 `App.OnFrameworkInitializationCompleted` 中同步做完所有工作，而是拆成两段：

1. 先创建服务容器和主窗口
2. 再通过 `AppStartupCoordinator` 异步执行预热任务

预热任务包括：

- 内置插件注册
- 外部插件发现与加载
- 插件变量注入
- 快捷键覆盖加载
- 首页报表注册

这样做的目标是减少 UI 首帧阻塞。

## 关闭流程

关闭流程由 `AppShutdownCoordinator` 统一执行：

- 逆序遍历已注册插件
- 停止插件
- 释放插件
- 最后释放宿主容器

与普通生命周期操作不同，关闭流程现在也复用了每插件执行门控，避免与正在进行的 `Start/Stop/Restart` 并发冲突。

## 插件生命周期

当前状态模型主要围绕以下阶段：

- `Discovered`
- `Loaded`
- `Running`
- `Stopping`
- `Faulted`
- `Unloaded`

普通启停由 `PluginLifecycleService` 管理。

关键约束：

- 同一插件的生命周期操作必须串行
- 关闭流程与普通生命周期操作共享门控
- UI 在解析插件视图前会先判断插件是否仍处于已初始化状态

## 关键服务

### `IPluginCatalogService`

职责：

- 保存运行期插件注册表
- 按 Id 快速查询插件
- 提供启用插件列表

### `IPluginLifecycleService`

职责：

- 启动、停止、重启插件
- 记录异常并更新插件状态

### `IPluginExecutionGate`

职责：

- 为每个插件提供独立串行执行门控
- 被生命周期服务与关闭协调器共享

### `IPluginDiscoveryService`

职责：

- 扫描插件目录
- 发现清单
- 按依赖顺序加载插件
- 汇总加载错误

### `IPluginVariableService`

职责：

- 持久化插件变量
- 按插件注入变量
- 提供默认值回退

### `IPluginValidationStatusService`

职责：

- 维护插件级变量校验状态
- 供设置页发布校验结果
- 供宿主标题区域显示提醒 tip

### `IHomeReportRegistry`

职责：

- 保存当前首页可展示的报表定义
- 按插件来源移除和重建报表集合
- 为首页插件提供聚合结果

### `IHomeReportRegistrationService`

职责：

- 监听插件目录变化和启用状态变化
- 从实现 `IHomeReportPlugin` 的插件收集报表
- 只保留当前可展示的报表定义

### `IAppDiagnosticsService`

职责：

- 收集启动、迁移、插件发现与关闭阶段的告警/错误
- 供监控页展示应用诊断

## 存储

统一使用 SQLite，数据库路径为：

`%APPDATA%/T-Orbit/t-orbit.db`

主要数据：

- 应用偏好
- 快捷键绑定
- 插件变量

## 首页报表链路

当前首页不是写死的静态欢迎页，而是一个报表聚合入口：

1. 启动阶段完成插件发现、变量注入和快捷键加载后，执行 `HomeReports`
2. `IHomeReportRegistrationService` 扫描已启用插件
3. 若插件实现 `IHomeReportPlugin`，则收集其 `IHomeReportProvider`
4. `IHomeReportRegistry` 汇总 `HomeReportDefinition`
5. `torbit.home` 读取注册表并按分组、排序渲染首页内容

## UI 状态同步

当前宿主的主页面状态主要由 `MainViewModel` 管理：

- 导航项构建
- 当前插件页面视图缓存
- 当前页头部动作
- 插件变量提醒 tip

为了避免关闭阶段异常，主界面在解析插件页面或头部动作前，会先判断插件是否仍已初始化。

插件页面头部还可以通过 `IPluginPageHeaderProvider` 输出：

- 上下文文本
- 指标项
- 状态徽标

## 当前值得继续优化的方向

- 将导航列表失效范围收窄，减少整表重建
- 为启动阶段增加显式“预热中”反馈
- 为应用诊断增加筛选与清理策略
- 让更多监控信息以只读状态模型暴露，而不是散落在 ViewModel 中做推导
