# godot

English | [简体中文](README.zh-CN.md)

Reusable **Godot 4 (4.2 / 4.3 / 4.4) GDExtension SDK** and **`std.gen` binding & `.gdextension` manifest generator** for [Lin](https://github.com/linlang-dev/lin) (`>= 0.22.0`).

> **Pure / FFI Boundary**: `godot` is a **non-pure** package because its runtime GDExtension C ABI layer (`src/gdextension.lin`, `src/classdb.lin`) uses `core.ffi` / `std.ffi`. Its `std.gen` codegen and CLI layers depend on the pure-Lin shared helper packages [`lin-community/bridge-core`](https://github.com/lin-community/bridge-core) and [`lin-community/gen-kit`](https://github.com/lin-community/gen-kit).

## Features

- **GDExtension 4.x C ABI Core (`src/gdextension.lin`, `src/classdb.lin`)**:
  - Exact `@ReprC` C ABI structs matching `gdextension_interface.h`: `GDExtensionInitialization`, `GDExtensionCallError`, `GDExtensionPropertyInfo`, `GDExtensionClassMethodInfo`, `GDExtensionClassCreationInfo2`.
  - Canonical `GDExtensionInitializationLevel`, `GDExtensionVariantType` (`Nil`..`PackedVector4Array`), method flags, property hints, and usage flags.
  - `GDExtensionInterface` proc lookup wrapper (`Proc` / `HasProc`) and `PopulateInitialization(...)` entry helper.
  - `GDExtensionClassDB` resolves `core.ffi.CFunc` wrappers for `string_name_new_with_utf8_chars`, `string_new_with_utf8_chars`, `classdb_register_extension_class2`, `classdb_register_extension_class_method`, `classdb_register_extension_class_property`, `classdb_register_extension_class_signal`, and `classdb_unregister_extension_class` through `GDExtensionInterface.Proc`, with nil/missing-proc validation during construction and argument validation returning structured `GodotError` (`GodotErrorKind`) on registration calls.
  - Headless-testable `ExtensionRegistry` managing classes, methods, properties, signals, and forward/reverse lifecycle callbacks by initialization stage, returning structured `GodotError` (`InvalidInput`, `Duplicate`, `NotFound`, `Allocation`, `Internal`, implementing `Eq` and `ToString`).
- **Godot Math, Builtin Classes & Variant Core (`src/variant.lin`, `src/builtin_classes.lin`, `src/object_bind.lin`)**:
  - `@ReprC` `Vector2` (8B), `Vector3` (12B), `Color` (16B), `Transform2D` (24B), hashed `StringName`, and idiomatic `Variant` tagged union.
  - `GodotMethodBind` / `ObjectBindApi` runtime method-bind wrapper.
  - `Callable`, `Signal`, and 17 core Godot 4 builtin class wrappers (`Object`, `RefCounted`, `Node`, `Node2D`, `Node3D`, `Control`, `Resource`, `PackedScene`, `Input`, `Engine`, `SceneTree`, `AudioStreamPlayer`, `Timer`, `Camera2D`, `Camera3D`, `CharacterBody2D`, `CharacterBody3D`).
- **`extension_api.json` Code Generator (`src/api_json_codegen.lin`)**:
  - Deterministic parser and Lin wrapper generator (`ParseExtensionApiJson`, `MapGodotApiTypeToLin`, `GenerateExtensionApiLin`, `GenerateExtensionApiFromJson`, `SanitizeLinIdent`, `ToPascalCase`, `ToUpperSnakeCase`).
- **`std.gen` Binding & `.gdextension` Manifest Generator (`src/codegen.lin`, `src/gen.lin`)**:
  - Parses `@GodotClass`, `@GodotMethod`, `@GodotExport`, and `@GodotSignal` annotations from `std.gen.Snapshot` (`phase = "sem"`) or direct Lin source.
  - Generates deterministic, warning-free Lin registration boilerplate (`godot_bindings.gen.lin`) exporting `@Export("<entrySymbol>")`. By default (`registrationBackend = .ClassDB`) the generated `InitializeLevel(.Scene)` callback registers classes/methods/properties/signals with Godot's real `ClassDB`, and `DeinitializeLevel(.Scene)` unregisters them. Selecting `registrationBackend = .Headless` keeps the generated code headless-only, driving `ExtensionRegistry` without any ClassDB calls.
  - Generates standard Godot 4 `.gdextension` manifests mapping `macos.arm64`, `windows.x86_64`, `linux.x86_64`, `linux.arm64`, `android.arm64`, `ios.arm64`, and `web.wasm32` to Lin `--shared`/`--static` artifacts.
  - Full `RunCli`, `RunCliWithOptions`, and `RunGenerator` integration with stale file cleanup and source-mapped diagnostics.

## Requirements

- **Lin**: `>= 0.22.0`
- **Dependencies**: `lin-community/bridge-core` (`>=0.1.0`), `lin-community/gen-kit` (`>=0.1.0`)

## Quick Start (`lin.toml` + `std.gen`)

```toml
[dependencies]
godot = { pkg = "lin-community/godot", version = "0.2.1" }

[[generators]]
name = "godot_gdext"
phase = "sem"
entry = "tools/godot_gen.lin"
output = "generated/godot"
```

```lin
// tools/godot_gen.lin
import godot

pub fun Main() -> I64 {
	// Default: generated lifecycle callbacks register with Godot's real ClassDB.
	godot.RunCli()
}
```

```lin
// src/player.lin
import godot

@godot.GodotClass(base: "Node2D")
@godot.GodotSignal(name: "health_changed", params: "new_health:I64")
pub struct Player {
	@godot.GodotExport(hint: "range", hintString: "0,1000,1")
	pub speed: F64 = 250.0
}

def Player {
	@godot.GodotMethod
	pub fun TakeDamage(var self, amount: I64) -> I64 {
		amount
	}
}
```

To generate headless-only boilerplate (for tests/tools that only exercise `ExtensionRegistry`):

```lin
import godot

pub fun Main() -> I64 {
	godot.RunCliWithOptions(godot.GeneratorOptions{ registrationBackend: .Headless })
}
```

## Known Limitations

- The generator emits **registration metadata** (class/method/property/signal names and `GDExtensionVariantType`s) and calls the real ClassDB registration/unregistration procs. It does not yet synthesize live `call_func` / `ptrcall_func` trampolines or `GDExtensionClassCreationInfo2` instance create/free callbacks, so those callbacks are registered as `null`; invoking bound methods/properties or instantiating extension classes in Godot requires supplying callback plumbing in the extension (and Godot may disable hot reload because `recreate_instance_func` is `null`).
- `@GodotClass(tool: true)` is recorded in the headless `ExtensionRegistry`; Godot's `GDExtensionClassCreationInfo2` has no separate tool flag.
- Real ClassDB registration requires Godot 4.2+ procs (`classdb_register_extension_class2`, `string_name_new_with_utf8_chars`, `string_new_with_utf8_chars`). If any required proc is missing or `getProcAddress`/`library` is null, `GDExtensionClassDB.New` returns an error and the generated `GdExtensionInit` returns `0` (load failure) instead of silently continuing.
- The Godot 4.2-4.4 GDExtension interface exposes no `String` / `StringName` destructor. Wrapper allocation buffers are freed after each registration call, but the host-side internal string reference created for each name may persist for process lifetime.

## Benchmarks

Recorded reference medians (`aarch64-macos`):

| Benchmark | Median |
| :--- | :---: |
| `BenchTransform2DXformAndColorHex` | `95.0 ns` |
| `BenchStringNameAndVariantLookup` | `75.5 ns` |
| `BenchGenerateBindingsFromSource` | `35.4 us` |
| `BenchGenerateExtensionApiFromJson` | `53.2 us` |

## License

Apache-2.0. See [LICENSE](LICENSE).
