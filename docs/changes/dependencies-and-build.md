# Dependencies and build

**Category:** dependencies and build

## Dependencies

- OpenSSL 4.1.1 from an overlay port in `version/vcpkg_overlay_ports/openssl`, POCO with `netssl`, and Detours, all from vcpkg in manifest mode with a pinned baseline, instead of the prebuilt libraries that were bundled before.
- nlohmann/json 3.12.0.

## Build

- Visual Studio 2026 (v145 toolset), configuration `Ark|x64`, vcpkg manifest mode with the `x64-windows-static-md` triplet.
- The solution writes `version.dll`, `version.pdb` and `ArkApi.lib` to `x64/Ark/` and copies `ArkApi.lib` to `out_lib/` for plugin builds. Its exports keep all 91 imports of the official 3.56 `ArkApi.lib`.
- The startup log shows the fork build (`3.56-pa.<n>`) on the line after `ARK: Server Api V3.56`.

## Compatibility

The API version stays 3.56, so plugins' `MinApiVersion` checks work as before.
