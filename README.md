# AseApi for Pre-Aquatica

This maintenance fork of [ArkServerApi/AseApi](https://github.com/ArkServerApi/AseApi) targets the Windows x64 ARK: Survival Evolved dedicated server on Steam's `preaquatica` branch, build `13834083`. Use the matching `ShooterGameServer.exe` and `ShooterGameServer.pdb`. The PDB used to verify the SDK declarations has GUID `FA575DE9-C456-42EC-B8E2-CFADB91AC9C9`, age `1`.

Aquatica server builds are maintained in [AseApi-Aquatica](https://github.com/bushome/AseApi-Aquatica).

## What's included

- Pre-Aquatica SDK corrections for native layouts and overloads.
- Cached symbol lookups and fixes for plugin unload, hooks, timers, and HTTP request callbacks.
- Background console logging, extra crash diagnostics, and pinned vcpkg dependencies.

The API reports version `3.56` and retains the legacy `GetLogSinks` interface used by existing plugins.

## Build

Open [`version.sln`](version.sln) in Visual Studio 2026 with MSVC `v145` and vcpkg manifest support. Build **Ark | x64**. The project resolves dependencies through the `x64-windows-static-md` triplet.

The solution writes `version.dll`, `version.pdb`, and `ArkApi.lib` to `x64/Ark/`. It also copies `ArkApi.lib` to `out_lib/` for plugin builds. Build the API before compiling plugins against these headers so the import library matches the SDK.

## Install on a Pre-Aquatica server

1. Stop the dedicated server.
2. Place the built `version.dll` in `ShooterGame/Binaries/Win64/` alongside the matching server executable and PDB. The API also loads `msdia140.dll` from this folder. Visual Studio provides it under `DIA SDK/bin/amd64/`.
3. Keep your existing `config.json` when upgrading. For a fresh install, use the included [`config.json`](config.json).
4. Start the server and check the API startup log and plugin load messages.

Crash diagnostics append exception details, active plugin callbacks, and registered plugin detours found on the stack to `ShooterGame/Binaries/Win64/logs/AseApiCrashContext.log`. Set `"CrashDiagnostics": false` under `settings` to disable the extra report. Set `"AsyncConsoleLog": false` there to restore synchronous console output.

## Verification

The x64 candidate retained all 91 imports from the official `ArkApi.lib`. The Pre-Aquatica PDB resolved all 14 core hook targets, and the checked layouts and crash diagnostics tests passed. Pre-Aquatica server startup and in-game plugin testing are pending.

Run the standalone crash diagnostics tests from x64 Developer PowerShell with `./tests/Run-CrashDiagnostics.ps1`.
