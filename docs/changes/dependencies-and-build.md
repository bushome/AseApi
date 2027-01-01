# Dependencies and build

**Category:** dependencies and build

## Dependencies

- OpenSSL 4.1.1 from an overlay port in `version/vcpkg_overlay_ports/openssl`, POCO with `netssl`, and Detours, all from vcpkg in manifest mode with a pinned baseline, instead of the prebuilt libraries that were bundled before.
- PCRE2 10.50, pinned in the vcpkg manifest for POCO's regular expression support.
- nlohmann/json 3.12.0.

## Build

- Visual Studio 2026 (v145 toolset), configuration `Ark|x64`, vcpkg manifest mode with the `x64-windows-static-md` triplet.
- The solution writes `version.dll` (the loader), `AseApi.dll` (the API), their `.pdb` files, `ArkApi.lib` and `AseApi.lib` to `x64/Ark/`, and copies both libraries to `out_lib/` for plugin builds. The exports of `version.dll` keep all 91 imports of the official 3.56 `ArkApi.lib`.
- The startup log shows the fork build (`3.56-pa.<n>`) on the line after `ARK: Server Api V3.56`.
- `version.dll` and `AseApi.dll` carry version information (Properties > Details in Explorer), generated at build time from the fork build label. Build `3.56-pa.1` has product version `3.56-pa.1` and file version `3.56.0.1`.

## Compatibility

The API version stays 3.56, so plugins' `MinApiVersion` checks work as before.

## How to verify it yourself

Run on a test server, never live. Our runs used the ASE dedicated server (Aquatica, v361.7; the pre-Aquatica checks on Steam build 13834083) with AseApi 3.56; the steps hold on any build where the functions involved are unchanged.

1. OpenSSL: `Select-String -Path ArkApi\AseApi.dll -Pattern 'OpenSSL 4' -SimpleMatch` finds the version string; `OpenSSL 1.1.1` doesn't.
2. HTTPS: with `"VerifyHttpsCertificates": true`, the startup log reports the root certificates it loaded, and plugin webhooks post without certificate errors.
3. Startup log: the line after `ARK: Server Api V3.56` shows the fork build.
4. File version: `(Get-Item ArkApi\AseApi.dll).VersionInfo.ProductVersion` in PowerShell shows the same build label.
