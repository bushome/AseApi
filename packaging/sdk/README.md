# AseApi SDK for the Steam preaquatica branch

This SDK targets the Steam preaquatica branch and uses API compatibility 3.56.

- Add `include` to your plugin's include paths. Existing plugins can continue
  using `Logger/Logger.h` and link `lib/ArkApi.lib` for the legacy loader interface.
- For modern logging, define `ASEAPI_SHARED_LOG_ONLY` for the plugin project,
  include `Logger/SharedLog.h`, and link `lib/AseApi.lib`. Use the runtime from
  the same fork with the shared logging entry point.
- Build `examples/SharedLogSample/SharedLogSample.vcxproj` as Release x64 in
  Visual Studio 2026 with vcpkg integration. Its manifest pins fmt 12.2.1
  and uses `x64-windows-static-md`. The output directory contains the
  sample DLL and its plugin manifest.

See the [plugin logging guide](https://github.com/bushome/AseApi/blob/v3.56-pa.4/docs/changes/logging-library.md) for modern fmt and spdlog setup.
