# Plugin Variable Management

[中文版](https://github.com/Tranlle/T-Orbit/wiki/Plugin-Variable-Management)

Related pages:

- [Wiki Home](https://github.com/Tranlle/T-Orbit/wiki/Home-en)
- [Architecture](https://github.com/Tranlle/T-Orbit/wiki/Architecture-en)
- [Plugin System](https://github.com/Tranlle/T-Orbit/wiki/Plugin-System-en)
- [Creating a Plugin](https://github.com/Tranlle/T-Orbit/wiki/Creating-a-Plugin-en)

## Goal

Plugin variable management solves three questions:

- How a plugin declares the configuration it needs
- How users manage that configuration in one place
- How plugins read or receive those values at runtime

## Declaring Variables

Plugins declare metadata with `PluginVariableDefinition`.

Example:

```csharp
public override IReadOnlyList<PluginVariableDefinition> VariableDefinitions =>
[
    new PluginVariableDefinition(
        Key: "MY_API_ENDPOINT",
        DefaultValue: "https://api.example.com",
        DisplayName: "API Endpoint",
        Description: "Base address of the external service"),
    new PluginVariableDefinition(
        Key: "MY_API_KEY",
        DefaultValue: "",
        DisplayName: "API Key",
        Description: "Credential used to access the external service",
        IsEncrypted: true)
];
```

## Storage Location

Plugin variables are persisted in SQLite:

- Table: `kv_store`
- Scope: `vars:{pluginId}`

Examples:

- `vars:torbit.migration`
- `vars:com.example.my-plugin`

## Reading Variables

### Option 1: Active Read

Read values through `IPluginVariableService.GetValue(pluginId, key)`.

Lookup order:

1. User-saved value
2. Plugin default value
3. `null`

### Option 2: Passive Injection

Implement `IPluginVariableReceiver` and let the host push values during the variable injection stage.

This fits configuration-object style plugins.

## Settings Page Behavior

The settings page is responsible for:

- Showing declared plugin variable templates
- Adding variables
- Editing variables
- Deleting variables
- Saving variables

Current policy:

- Validation does not block settings persistence
- The settings page publishes validation results
- Validation reminders are shown near the target plugin page, not as a save blocker inside settings

## Plugin-Level Reminder

The host supports plugin-level variable reminders:

- Settings recalculates validation state after editing and saving
- The host reads the current validation state when navigating to a plugin page
- If issues exist, the host shows a variable reminder tip near the page title area

This means:

- The settings page does not own the business interruption flow
- The plugin page is where the user sees whether that plugin is currently ready to work

## Validation Boundary

The host only provides a shared publication and reminder mechanism. It does not interpret plugin business semantics.

Validation rules still come from plugin metadata and validators, for example:

- Required values
- Allowed values
- Format restrictions
- Regex constraints

## Current Recommendations

- Always provide clear `DisplayName` and `Description`
- Mark sensitive variables with `IsEncrypted`
- Do not assume injected values are always valid
- If a plugin depends heavily on variables, add business-oriented explanation on the plugin page in addition to the host reminder
