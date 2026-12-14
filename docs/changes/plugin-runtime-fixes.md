# Declarations, symbol lookups, plugin lifetime and runtime fixes

**Category:** bug fixes and headers · **Affects:** every plugin

**Author:** DGStudiosProduction. Carried in both maintained AseApi lines (Aquatica and pre-Aquatica).

## Problem

- Many declarations didn't match the server: wrong argument counts and types, overloads bound to the wrong function, missing static class getters, wrong struct sizes and field types.
- An unknown function name resolved to a meaningless address instead of failing.
- Commands, hooks, timers and HTTP requests a plugin registered stayed registered after it unloaded, and an exception thrown from a plugin callback could take the server down.

## Change

- Headers checked against the server's PDB and corrected. Old declarations that can't work are kept as deprecated so existing plugin source still compiles, and each plugin that uses one is reported once in the log.
- Unknown names no longer resolve to an address. Overloads can be addressed by signature. Lookups are cached per call site.
- Commands, hooks, timers and requests registered by a plugin are removed when it unloads. Exceptions from plugin callbacks are caught.
- HTTP request threads are pooled. Timer and hook chain fixes.
- New `config.json` settings under `settings`, all defaulting to the old behaviour: `VerifyHttpsCertificates`, `MaxRequestThreads`, `FlushLogsImmediately`, `LegacyHttpStatusResult`, `UnloadPluginOnInitFailure`, `UsePdbCache`, `HttpKeepAlive`.

## Compatibility

Exports are kept, so existing plugin binaries keep loading. Plugins rebuilt against these headers get the corrected declarations; source that uses a deprecated declaration still compiles and is reported once at run time.

## Testing

Tested on the Aquatica line, where it runs on every live map: see [AseApi-Aquatica](https://github.com/bushome/AseApi-Aquatica/blob/main/docs/changes/plugin-runtime-fixes.md). On this line, the build keeps all 91 imports of the official `ArkApi.lib`, and the pre-Aquatica PDB resolved all 14 core hook targets. Server and in-game tests of this line's own `version.dll` are pending.
