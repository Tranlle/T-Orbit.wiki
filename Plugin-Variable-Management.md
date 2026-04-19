# Plugin Variable Management

[English Version](https://github.com/Tranlle/T-Orbit/wiki/Plugin-Variable-Management-en)

相关文档：

- [Wiki Home](https://github.com/Tranlle/T-Orbit/wiki/Home)
- [Architecture](https://github.com/Tranlle/T-Orbit/wiki/Architecture)
- [Plugin System](https://github.com/Tranlle/T-Orbit/wiki/Plugin-System)
- [Creating a Plugin](https://github.com/Tranlle/T-Orbit/wiki/Creating-a-Plugin)

## 目标

插件变量管理用于解决三类问题：

- 插件如何声明自己需要哪些配置
- 用户如何统一管理这些配置
- 插件运行时如何读取与接收这些配置

## 变量声明

插件通过 `PluginVariableDefinition` 声明变量元数据。

示例：

```csharp
public override IReadOnlyList<PluginVariableDefinition> VariableDefinitions =>
[
    new PluginVariableDefinition(
        Key: "MY_API_ENDPOINT",
        DefaultValue: "https://api.example.com",
        DisplayName: "API 地址",
        Description: "外部服务的基础地址"),
    new PluginVariableDefinition(
        Key: "MY_API_KEY",
        DefaultValue: "",
        DisplayName: "API Key",
        Description: "访问外部服务使用的密钥",
        IsEncrypted: true)
];
```

## 存储位置

插件变量持久化到 SQLite：

- 表：`kv_store`
- scope：`vars:{pluginId}`

示例：

- `vars:torbit.migration`
- `vars:com.example.my-plugin`

## 读取方式

### 方式一：主动读取

通过 `IPluginVariableService.GetValue(pluginId, key)` 获取变量值。

查找顺序：

1. 用户保存值
2. 插件默认值
3. `null`

### 方式二：被动注入

插件实现 `IPluginVariableReceiver`，宿主会在变量注入阶段推送值。

这适合配置对象型插件。

## 设置页中的行为

设置页负责：

- 展示插件声明的变量模板
- 新增变量
- 编辑变量
- 删除变量
- 保存变量

当前策略已经调整为：

- 变量校验不会阻止设置保存
- 设置页负责发布校验结果
- 提醒展示在对应插件页标题旁，而不是在设置页里阻塞用户

## 插件级提醒

当前宿主支持插件级变量提醒：

- 设置页在编辑和保存后都会重新计算每个插件的变量校验结果
- 宿主在切换到插件页面时，会读取该插件当前校验状态
- 如果存在问题，会在标题旁展示“变量提醒” tip

这意味着：

- 设置页不负责“卡住流程”
- 插件页负责“提示当前插件还能不能正常工作”

## 校验责任边界

宿主只提供统一状态发布与提醒承载，不理解插件业务语义。

校验规则本身仍由插件元数据和校验器决定，例如：

- 必填
- 允许值范围
- 格式限制
- 正则约束

## 当前建议

- 变量定义尽量明确 `DisplayName` 与 `Description`
- 敏感变量标记 `IsEncrypted`
- 插件收到变量后，不要假设值一定有效
- 关键插件页面应根据变量提醒状态再给出更贴近业务的解释
