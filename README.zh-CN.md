# godot

[English](README.md) | 简体中文

面向 [Lin](https://github.com/linlang-dev/lin)（`>= 0.22.0`）的可复用 **Godot 4（4.2 / 4.3 / 4.4）GDExtension SDK** 以及 **`std.gen` 绑定代码与 `.gdextension` 清单生成器**。

> **纯 Lin / FFI 边界**：`godot` 为**非纯 Lin** 包，因为其运行时 GDExtension C ABI 层（`src/gdextension.lin`、`src/classdb.lin`）使用了 `core.ffi` / `std.ffi`。其 `std.gen` 代码生成与 CLI 层依赖纯 Lin 共享辅助包 [`lin-community/bridge-core`](https://github.com/lin-community/bridge-core) 与 [`lin-community/gen-kit`](https://github.com/lin-community/gen-kit)。

## 功能特性

- **GDExtension 4.x C ABI 核心（`src/gdextension.lin`、`src/classdb.lin`）**：
  - 与 `gdextension_interface.h` 精确对应的 `@ReprC` C ABI 结构体：`GDExtensionInitialization`、`GDExtensionCallError`、`GDExtensionPropertyInfo`、`GDExtensionClassMethodInfo`、`GDExtensionClassCreationInfo2`。
  - 标准 `GDExtensionInitializationLevel`、`GDExtensionVariantType`（`Nil`..`PackedVector4Array`）、方法标志、属性提示与使用标志。
  - `GDExtensionInterface` 过程查找封装（`Proc` / `HasProc`）以及 `PopulateInitialization(...)` 入口辅助函数。
  - `GDExtensionClassDB` 通过 `GDExtensionInterface.Proc` 解析 `string_name_new_with_utf8_chars`、`string_new_with_utf8_chars`、`classdb_register_extension_class2`、`classdb_register_extension_class_method`、`classdb_register_extension_class_property`、`classdb_register_extension_class_signal` 与 `classdb_unregister_extension_class` 的 `core.ffi.CFunc` 包装器，在构造阶段检查空指针或缺失过程，在注册调用阶段校验参数并返回结构化 `GodotError`（`GodotErrorKind`）。
  - 支持无头测试的 `ExtensionRegistry`，按初始化阶段管理类、方法、属性、信号及正向/反向生命周期回调，注册 API 统一返回结构化 `GodotError`（`InvalidInput`、`Duplicate`、`NotFound`、`Allocation`、`Internal`，实现 `Eq` 与 `ToString`）。
- **Godot 数学、内置类封装与 Variant 核心（`src/variant.lin`、`src/builtin_classes.lin`、`src/object_bind.lin`）**：
  - `@ReprC` `Vector2`（8B）、`Vector3`（12B）、`Color`（16B）、`Transform2D`（24B）、带哈希的 `StringName` 以及地道 `Variant` 标签联合体。
  - `GodotMethodBind` / `ObjectBindApi` 运行时方法绑定封装。
  - `Callable`、`Signal` 与 17 个核心 Godot 4 类封装（`Object`、`RefCounted`、`Node`、`Node2D`、`Node3D`、`Control`、`Resource`、`PackedScene`、`Input`、`Engine`、`SceneTree`、`AudioStreamPlayer`、`Timer`、`Camera2D`、`Camera3D`、`CharacterBody2D`、`CharacterBody3D`）。
- **`extension_api.json` 代码生成器（`src/api_json_codegen.lin`）**：
  - 确定性解析与 Lin 封装生成（`ParseExtensionApiJson`、`MapGodotApiTypeToLin`、`GenerateExtensionApiLin`、`GenerateExtensionApiFromJson`、`SanitizeLinIdent`、`ToPascalCase`、`ToUpperSnakeCase`）。
- **`std.gen` 绑定与 `.gdextension` 清单生成器（`src/codegen.lin`、`src/gen.lin`）**：
  - 从 `std.gen.Snapshot`（`phase = "sem"`）或直接从 Lin 源码解析 `@GodotClass`、`@GodotMethod`、`@GodotExport` 与 `@GodotSignal` 注解。
  - 生成确定性、零警告的 Lin 注册样板代码（`godot_bindings.gen.lin`）并导出 `@Export("<entrySymbol>")`。默认（`registrationBackend = .ClassDB`）下生成的 `InitializeLevel(.Scene)` 回调会向 Godot 真实 `ClassDB` 注册类/方法/属性/信号，`DeinitializeLevel(.Scene)` 会将其注销。选择 `registrationBackend = .Headless` 可保持生成代码仅使用无头 `ExtensionRegistry`，不调用 ClassDB。
  - 生成标准 Godot 4 `.gdextension` 清单，将 `macos.arm64`、`windows.x86_64`、`linux.x86_64`、`linux.arm64`、`android.arm64`、`ios.arm64` 与 `web.wasm32` 映射至 Lin `--shared`/`--static` 产物。
  - 完整的 `RunCli`、`RunCliWithOptions` 与 `RunGenerator` 集成，支持过期文件清理与带源码位置的诊断。

## 环境要求

- **Lin**：`>= 0.22.0`
- **依赖**：`lin-community/bridge-core`（`>=0.1.0`）、`lin-community/gen-kit`（`>=0.1.0`）

## 快速开始（`lin.toml` + `std.gen`）

在 `lin.toml` 中添加依赖与生成器配置：

```toml
[dependencies]
godot = { pkg = "lin-community/godot", version = "0.2.4" }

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
	// 默认：生成的生命周期回调向 Godot 真实 ClassDB 注册。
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

如需生成仅面向无头测试（只操作 `ExtensionRegistry`）的样板代码：

```lin
import godot

pub fun Main() -> I64 {
	godot.RunCliWithOptions(godot.GeneratorOptions{ registrationBackend: .Headless })
}
```

## 已知限制

- 生成器输出的是**注册元数据**（类/方法/属性/信号名称与 `GDExtensionVariantType`）并调用真实的 ClassDB 注册/注销过程。目前尚未自动合成运行时 `call_func` / `ptrcall_func` 跳板或 `GDExtensionClassCreationInfo2` 实例创建/释放回调，因此这些回调会以 `null` 注册；在 Godot 中调用绑定方法/属性或实例化扩展类仍需自行提供回调衔接（且因 `recreate_instance_func` 为 `null`，Godot 可能禁用热重载）。
- `@GodotClass(tool: true)` 仅记录在无头 `ExtensionRegistry` 中；Godot 的 `GDExtensionClassCreationInfo2` 无独立 tool 标志位。
- 真实 ClassDB 注册需要 Godot 4.2+ 提供的过程（`classdb_register_extension_class2`、`string_name_new_with_utf8_chars`、`string_new_with_utf8_chars`）。若缺少任意必需过程或 `getProcAddress`/`library` 为空，`GDExtensionClassDB.New` 将返回错误，生成的 `GdExtensionInit` 返回 `0`（加载失败）而不会静默继续。
- Godot 4.2–4.4 GDExtension 接口未暴露 `String` / `StringName` 析构函数。包装器分配缓冲在每次注册调用后释放，但宿主侧为每个名称创建的内部字符串引用可能在进程生命周期内保留。

## 性能基准

参考中位数（`aarch64-macos`）：

| 基准项 | 中位数 |
| :--- | :---: |
| `BenchTransform2DXformAndColorHex` | `95.0 ns` |
| `BenchStringNameAndVariantLookup` | `75.5 ns` |
| `BenchGenerateBindingsFromSource` | `35.4 us` |
| `BenchGenerateExtensionApiFromJson` | `53.2 us` |

## 许可证

Apache-2.0。详见 [LICENSE](LICENSE)。
