# Theme Customization

[English Version](https://github.com/Tranlle/T-Orbit/wiki/Theme-Customization-en)

相关文档：

- [Wiki Home](https://github.com/Tranlle/T-Orbit/wiki/Home)
- [Architecture](https://github.com/Tranlle/T-Orbit/wiki/Architecture)
- [Plugin System](https://github.com/Tranlle/T-Orbit/wiki/Plugin-System)

T-Orbit 使用 `TOrbit.Designer` 统一管理主题与调色板。

## 主题来源

当前主题来源分为两类：

- 内置调色板
- `themes/` 目录中的外部 JSON 调色板

## 设置页能力

设置页当前支持：

- 切换内置配色
- 切换扩展配色
- 切换字体方案
- 配置主题目录

## 设计目标

- 所有插件共用同一套设计 token
- 尽量通过 `DynamicResource` 获取颜色和字体
- 插件页面不重复定义宿主级主题逻辑

## 插件开发建议

- 直接复用设计系统控件
- 颜色优先使用宿主主题资源
- 避免在插件里硬编码大面积颜色
