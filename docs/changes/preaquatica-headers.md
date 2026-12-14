# Pre-Aquatica header fixes

**Category:** game compatibility and headers · **Affects:** plugins that use these declarations

The SDK declarations were matched to the pre-Aquatica dedicated server: Steam `preaquatica` branch, build `13834083`, PDB GUID `FA575DE9-C456-42EC-B8E2-CFADB91AC9C9`, age `1`.

- Native layouts and overload keys validated against that PDB.
- The older structure-placement signatures and the `FDefaultAllocator` symbol keys this build uses are kept (the Aquatica build renamed them).
- `UProperty` `Get`/`Set` in `UE.h` use `reinterpret_cast` instead of `std::bit_cast`. `std::bit_cast` needs C++20, and since it sits in a template the header failed to parse in any C++17 plugin (Permissions, for one); for a pointer-to-pointer cast the two are the same operation.

Aquatica server builds are maintained separately in [AseApi-Aquatica](https://github.com/bushome/AseApi-Aquatica).

## Compatibility

Use the `ShooterGameServer.exe` and `ShooterGameServer.pdb` of that build. Plugins that use these declarations should be rebuilt against these headers; C++17 plugins compile against them.

## How to verify it yourself

1. Start a pre-Aquatica server (Steam `preaquatica` branch, build `13834083`, with its own `ShooterGameServer.pdb`) with this API. The API reads the PDB at startup and logs any function it can't find; the 14 core hook targets resolve.
2. Build a C++17 plugin against these headers that uses `UProperty::Get` or `Set`: it compiles (with the stock 3.56 headers it fails, because `std::bit_cast` needs C++20).

## Testing

Layouts checked against the PDB; the 14 core hook targets resolve; Permissions built as C++17 against these headers.
