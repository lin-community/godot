# godot

Reusable **Godot 4 (4.2 / 4.3 / 4.4) GDExtension SDK** and **`std.gen` binding & `.gdextension` manifest generator** for Lin, with zero external package dependencies.

## Features

- **GDExtension 4.x C ABI Core (`src/gdextension.lin`)**:
  - Exact `@ReprC` C ABI structs matching `gdextension_interface.h`: `GDExtensionInitialization`, `GDExtensionCallError`, `GDExtensionPropertyInfo`, `GDExtensionClassMethodInfo`, `GDExtensionClassCreationInfo2`.
  - Canonical `GDExtensionInitializationLevel`, `GDExtensionVariantType` (`Nil`..`PackedVector4Array`), method flags, property hints, and usage flags.
  - `GDExtensionInterface` proc lookup wrapper and `PopulateInitialization(...)` entry helper.
  - Headless-testable `ExtensionRegistry` managing classes, methods, properties, signals, and forward/reverse lifecycle callbacks by initialization stage.
- **Godot Math & Variant Core (`src/variant.lin`)**:
  - `@ReprC` `Vector2` (8B), `Vector3` (12B), `Color` (16B), `Transform2D` (24B), hashed `StringName`, and idiomatic `Variant` tagged union.
- **`std.gen` Binding & `.gdextension` Manifest Generator (`src/codegen.lin`, `src/gen.lin`)**:
  - Parses `@GodotClass`, `@GodotMethod`, `@GodotExport`, and `@GodotSignal` annotations from `std.gen.Snapshot` (`phase = "sem"`) or direct Lin source.
  - Generates deterministic, warning-free Lin registration boilerplate (`godot_bindings.gen.lin`) exporting `@Export("<entrySymbol>")` plus class/property/method/signal registration hooks.
  - Generates standard Godot 4 `.gdextension` manifests mapping `macos.arm64`, `windows.x86_64`, `linux.x86_64`, `linux.arm64`, `android.arm64`, `ios.arm64`, and `web.wasm32` to Lin `--shared`/`--static` artifacts.
  - Full `RunCli`, `RunCliWithOptions`, and `RunGenerator` integration with stale file cleanup and source-mapped diagnostics.

## Quick Start (`lin.toml` + `std.gen`)

```toml
[dependencies]
godot = { git = "https://github.com/lin-community/godot", version = "^0.1.0" }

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

## License

Apache-2.0. See [LICENSE](LICENSE).
