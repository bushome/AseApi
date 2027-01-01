# AseApi (pre-Aquatica)

Server API for **ARK: Survival Evolved** dedicated servers: loads C++ plugins and gives them access to the game's functions and data. This repository targets the Windows x64 ASE dedicated server on Steam's **`preaquatica`** branch, build `13834083`. Use the matching `ShooterGameServer.exe` and `ShooterGameServer.pdb`; the PDB used to verify the SDK declarations has GUID `FA575DE9-C456-42EC-B8E2-CFADB91AC9C9`, age `1`.

This is an independently maintained fork of [ArkServerApi/AseApi](https://github.com/ArkServerApi/AseApi), based on 3.56. It is not affiliated with the ArkServerApi team, and the changes in it are maintained here, separately from the upstream project.

## Which repository to use

| ASE dedicated server build | Repository |
|---|---|
| Pre-Aquatica (Steam `preaquatica` branch, build `13834083`) | this one |
| Aquatica (current Steam build, v361.7) | [bushome/AseApi-Aquatica](https://github.com/bushome/AseApi-Aquatica) |

The two lines share the runtime and non-game headers; game declarations are checked against each build's own PDB.

## Requirement: a current Visual C++ runtime

The API is built with Visual Studio 2026 and needs the x64 Visual C++ runtime, version 14.44 or later, in `ShooterGame\Binaries\Win64`: `msvcp140*.dll` (including `msvcp140_atomic_wait.dll`), `vcruntime140*.dll` and `concrt140.dll`, from the latest Visual C++ Redistributable or a Visual Studio 2026 install. The server loads the runtime files in its own folder instead of the system's, and an ASE install can still carry old ones (the `preaquatica` branch ships the 2018 runtime, 14.16).

With a runtime that is too old the server fails to start with `0xc0000142`, and the Windows Application log shows an access violation (`0xc0000005`) in `MSVCP140.dll`. ASE no longer gets game updates, so only a fresh install or a SteamCMD `validate` puts old runtime files in `Win64`; copy the current ones in after either.

## Changes from AseApi 3.56

Each change has its own page in [docs/changes](docs/changes/README.md) with the problem, the change, compatibility notes and test results.

### Bug fixes and headers

- Declarations checked against the server's PDB, unknown names no longer resolve to an address, cached lookups, plugin registrations removed on unload, plugin callback exceptions caught, pooled request threads (by DGStudiosProduction). [Details](docs/changes/plugin-runtime-fixes.md)
- SDK declarations matched to the pre-Aquatica PDB; `UProperty` accessors compile in C++17 plugins. [Details](docs/changes/preaquatica-headers.md)
- `TIndirectArray`, `FCrc::MemCrc32` and `FString::Format` header fixes. [Details](docs/changes/header-safety-fixes.md)
- Installing a hook no longer suspends other server threads, which could freeze the server alongside a plugin that suspends threads itself (a profiler, for example). [Details](docs/changes/hook-installation.md)
- An HTTP response that is cut off counts as failed. Before, the plugin was told it succeeded, with missing data. [Details](docs/changes/http-cut-off-responses.md)
- Files, handles and Windows objects are released on every path, and `msdia140.dll` is unloaded once the server's symbols have been read. [Details](docs/changes/resource-ownership.md)
- A plugin update that has to wait, such as ArkShop while ArkShopUI is loaded, no longer saves the world every ten seconds. [Details](docs/changes/reload-retries.md)

### Plugin compatibility

- `version.dll` is now a small loader, and the API is `ArkApi\AseApi.dll`. Existing plugins need no rebuild; both files are needed. [Details](docs/changes/loader-split.md)
- Plugins built with the legacy logging interface can also load on the official AseApi if they use only its exports. [Details](docs/changes/official-api-compat.md)

### Performance

- Console log lines are written on a background thread. No plugin rebuild needed; `"AsyncConsoleLog": false` under `settings` restores the old behaviour. [Details](docs/changes/async-console-log.md)

### Diagnostics

- When the server's crash reporter runs, the API adds exception details, the running plugin callbacks and plugin detours on the stack to `ShooterGame/Binaries/Win64/logs/AseApiCrashContext.log`. `"CrashDiagnostics": false` under `settings` turns it off. [Details](docs/changes/crash-diagnostics.md)

### Updates

- Optional: the API tells you when a newer release is out, in its log and, if you like, in Discord. It never downloads or replaces anything. Off by default; `"UpdateCheck": true` under `settings` turns it on. [Details](docs/changes/update-check.md)

### Dependencies and build

- OpenSSL 4.1.1, POCO and Detours from vcpkg with a pinned baseline; nlohmann/json 3.12.0. [Details](docs/changes/dependencies-and-build.md)
- Atlas support removed: this API is for ASE only, and the Ark headers no longer depend on include order. [Details](docs/changes/atlas-removed.md)

### Plugin logging

Existing 3.56 plugins can keep their logger and import library. Plugin developers
can use fmt 12.2.1 and spdlog 1.17.0 and send messages to the shared server log
through `<Logger/SharedLog.h>`. [SDK setup and examples](docs/changes/logging-library.md)

The [release SDK ZIP](https://github.com/bushome/AseApi/releases/latest) includes
the public headers, both import libraries and a sample pinned to fmt 12.2.1.

The API reports version `3.56`, so plugins' `MinApiVersion` checks work as before.

## Build

Open [`version.sln`](version.sln) in Visual Studio 2026 with MSVC `v145` and vcpkg manifest support. Build **Ark | x64**. The project resolves dependencies through the `x64-windows-static-md` triplet.

`version.sln` builds the API (`version/AseApi.vcxproj`) and then the loader (`loader/AseApiLoader.vcxproj`). It writes `version.dll`, `AseApi.dll`, their `.pdb` files, `ArkApi.lib` and `AseApi.lib` to `x64/Ark/`, and copies both libraries to `out_lib/` for plugin builds. Build the API before compiling plugins against these headers so the import library matches the SDK.

## Install on a pre-Aquatica server

1. Stop the dedicated server.
2. Place the built `version.dll` in `ShooterGame/Binaries/Win64/` alongside the matching server executable and PDB, and `AseApi.dll` in the `ArkApi` folder there. Both are needed: `version.dll` is the loader, `AseApi.dll` the API. The API also loads `msdia140.dll` from `Win64`. Visual Studio provides it under `DIA SDK/bin/amd64/`, or use [bushome/ASEBinaries](https://github.com/bushome/ASEBinaries).
3. Replace the Visual C++ runtime files in the same folder with current x64 versions; see [the requirement above](#requirement-a-current-visual-c-runtime). A stock `preaquatica` install has the 2018 runtime and won't start with the API until they are replaced.
4. Keep your existing `config.json` when upgrading. For a fresh install, use the included [`config.json`](config.json).
5. Start the server and check the API startup log and plugin load messages.

## Verification

The x64 build keeps all 91 imports from the official `ArkApi.lib`. The pre-Aquatica PDB resolved all 14 core hook targets, and the checked layouts and crash diagnostics tests passed. Plugins built against these headers loaded on a pre-Aquatica server running the official AseApi. Server and in-game tests of this repository's own `version.dll` are pending.

Run the standalone crash diagnostics tests from an x64 Developer PowerShell with `./tests/Run-CrashDiagnostics.ps1`.

## AI assistance

The code reviews and the changes in this fork were done with the help of AI models: Claude Opus 5.5 and GPT 6.2 Sol. Work from 2026-12-21 onward uses Claude Opus 5.6 in place of Opus 5.5. Every change is tested privately on a separate test server first. Changes shared with the Aquatica line also run on the maintainer's live production cluster (Aquatica), where they get further review under real player load; this pre-Aquatica build itself doesn't run there. The steps to check them yourself are in [docs/changes](docs/changes/README.md).

The coding conventions and the review and testing process are documented in [bushome/standards](https://github.com/bushome/standards).

## History and credits

AseApi is published upstream by the `ArkServerApi` organization and descends from the original ASE Server API by Michidu ([Michidu/ARK-Server-API](https://github.com/Michidu/ARK-Server-API)). This fork builds on their work; changes by other contributors are credited on their pages in [docs/changes](docs/changes/README.md).

## License

MIT. See [LICENSE](LICENSE).
