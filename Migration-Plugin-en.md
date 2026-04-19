# Migration Plugin

[中文版](https://github.com/Tranlle/T-Orbit/wiki/Migration-Plugin)

Related pages:

- [Wiki Home](https://github.com/Tranlle/T-Orbit/wiki/Home-en)
- [Plugin Variable Management](https://github.com/Tranlle/T-Orbit/wiki/Plugin-Variable-Management-en)
- [Creating a Plugin](https://github.com/Tranlle/T-Orbit/wiki/Creating-a-Plugin-en)

`torbit.migration` is the current EF Core migration plugin in this repository.

## Capabilities

- Manage multiple database connection profiles
- Create migrations
- Apply migrations
- Roll back migrations
- Read and save migration settings

## Variable Support

The plugin currently supports injecting a default connection string through plugin variables.

Typical scenarios:

- When the user opens the migration page for the first time, the default connection can be prefilled into a profile
- When the user has not configured a connection manually yet, the injected host value can act as the fallback

## Configuration Sources

Plugin configuration currently comes from two parts:

1. Migration settings saved by the plugin itself
2. Host-injected `MigrationVariables`

## Current Implementation Focus

- Uses a dedicated configuration store for migration settings
- Supports variable-injected default connection values
- Already has focused tests covering default connection injection behavior

## Recommendations

- If connection data is sensitive, prefer plugin variables instead of hard-coding values in configuration files
- If the plugin grows further, provider-specific options can also be moved into the variable model
