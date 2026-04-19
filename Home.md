# T-Orbit Wiki

[English Version](https://github.com/Tranlle/T-Orbit/wiki/Home-en)

T-Orbit 是一个插件化桌面工具宿主。Wiki 用于说明当前架构、插件系统、变量管理、主题系统和插件开发方式。

相关入口：

- [README](https://github.com/Tranlle/T-Orbit/blob/main/README.md)
- [Architecture](https://github.com/Tranlle/T-Orbit/wiki/Architecture)
- [Plugin System](https://github.com/Tranlle/T-Orbit/wiki/Plugin-System)
- [Plugin Variable Management](https://github.com/Tranlle/T-Orbit/wiki/Plugin-Variable-Management)
- [Theme Customization](https://github.com/Tranlle/T-Orbit/wiki/Theme-Customization)
- [Migration Plugin](https://github.com/Tranlle/T-Orbit/wiki/Migration-Plugin)
- [Creating a Plugin](https://github.com/Tranlle/T-Orbit/wiki/Creating-a-Plugin)

## 文档索引

### 核心概念

- [Architecture](https://github.com/Tranlle/T-Orbit/wiki/Architecture)
  说明宿主分层、启动流程、关闭流程、首页报表注册、诊断通道和关键服务边界。

- [Plugin System](https://github.com/Tranlle/T-Orbit/wiki/Plugin-System)
  说明插件契约、生命周期、加载方式、目录插件结构、首页报表扩展和插件执行门控。

### 功能说明

- [Plugin Variable Management](https://github.com/Tranlle/T-Orbit/wiki/Plugin-Variable-Management)
  说明变量声明、设置页管理、运行期注入和插件级提醒。

- [Theme Customization](https://github.com/Tranlle/T-Orbit/wiki/Theme-Customization)
  说明主题目录、调色板和扩展方式。

- [Migration Plugin](https://github.com/Tranlle/T-Orbit/wiki/Migration-Plugin)
  说明迁移插件的连接配置、变量注入和使用方式。

### 开发指南

- [Creating a Plugin](https://github.com/Tranlle/T-Orbit/wiki/Creating-a-Plugin)
  从零创建一个插件的最短路径。

## 推荐阅读顺序

1. 先看 [Architecture](https://github.com/Tranlle/T-Orbit/wiki/Architecture)
2. 再看 [Plugin System](https://github.com/Tranlle/T-Orbit/wiki/Plugin-System)
3. 开发配置型插件时看 [Plugin Variable Management](https://github.com/Tranlle/T-Orbit/wiki/Plugin-Variable-Management)
4. 要接入新插件时看 [Creating a Plugin](https://github.com/Tranlle/T-Orbit/wiki/Creating-a-Plugin)

## 当前实现补充

- `torbit.home` 是当前内置首页插件，用来聚合内置报表和插件注入报表。
- 宿主启动阶段会执行 `HomeReports` 注册步骤，把已启用插件提供的报表定义汇总到首页。
- 插件除了主页面和头部动作外，还可以通过页头模型和首页报表扩展宿主体验。
