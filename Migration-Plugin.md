# Migration Plugin

[English Version](https://github.com/Tranlle/T-Orbit/wiki/Migration-Plugin-en)

相关文档：

- [Wiki Home](https://github.com/Tranlle/T-Orbit/wiki/Home)
- [Plugin Variable Management](https://github.com/Tranlle/T-Orbit/wiki/Plugin-Variable-Management)
- [Creating a Plugin](https://github.com/Tranlle/T-Orbit/wiki/Creating-a-Plugin)

`torbit.migration` 是当前仓库中的 EF Core 迁移插件。

## 提供的能力

- 管理多个数据库连接 Profile
- 生成迁移
- 执行迁移
- 回滚迁移
- 读取和保存迁移设置

## 变量支持

该插件当前支持通过插件变量注入默认连接串。

典型场景：

- 首次打开迁移页时，自动把默认连接串带入 Profile
- 用户未手动配置连接时，使用宿主注入值作为默认值

## 配置来源

插件配置主要来自两部分：

1. 插件自身保存的迁移设置
2. 宿主注入的 `MigrationVariables`

## 当前实现重点

- 使用独立配置存储对象管理迁移设置
- 支持变量注入默认连接串
- 已有专项测试覆盖默认连接串注入行为

## 建议

- 如果连接信息包含敏感内容，优先通过插件变量而不是写死在配置文件中
- 如需进一步扩展，可考虑把 provider 特定选项也纳入变量模型
