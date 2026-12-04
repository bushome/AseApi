# AseApi

This branch targets the Windows ARK: Survival Evolved Pre-Aquatica dedicated server from Steam build 13834083. Use the matching `ShooterGameServer.exe` and `ShooterGameServer.pdb`. The SDK declarations checked for this port use PDB GUID `FA575DE9-C456-42EC-B8E2-CFADB91AC9C9`, age 1.

Build `version.sln` as `Ark | x64` with MSVC v145 and vcpkg manifest mode. The API still reports version 3.56 and uses the existing spdlog/fmt interface.

The native crash reporter adds exception details, active plugin callbacks, and registered plugin detours found on the stack to `ShooterGame/Binaries/Win64/logs/AseApiCrashContext.log`. Set `"CrashDiagnostics": false` under `settings` to disable that report. Set `"AsyncConsoleLog": false` to restore synchronous console output. Both settings default to enabled.

Run the standalone crash diagnostics tests from x64 Developer PowerShell with `./tests/Run-CrashDiagnostics.ps1`.
