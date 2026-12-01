# OpenIDEA Goctl

[简体中文](README.zh-CN.md)

An OpenIDEA plugin for [go-zero](https://github.com/zeromicro/go-zero) development. It adds `.api` language support, go-zero DSL diagnostics and navigation, `.tpl` highlighting, and `goctl` code-generation actions.

## Features

- Edit `.api` files with syntax highlighting, outline, folding, snippets, and starter file templates.
- See inline diagnostics for common go-zero DSL issues, including invalid or missing syntax versions, duplicate declarations and routes, unresolved types, import cycles, and mismatched imported syntax versions.
- Navigate from a route or field type to its declaration, including references across imported `.api` files. Use Find Usages or the declaration gutter marker to locate references.
- Generate Go services with `goctl api go` and zRPC services with `goctl rpc protoc`.
- Highlight go-zero `.tpl` files, including Go template actions and foldable template blocks.
- Initialize the installed goctl version's built-in templates in a chosen custom home directory.
- Create starter `.api` and `.proto` files from OpenIDEA's New File menu.

## Compatibility and requirements

- OpenIDEA with plugin API **1.13 or later**. This package is built against plugin API 1.13 and declares `engines.openidea = "^1.13"`.
- `goctl` available on the OpenIDEA process `PATH` for code generation and template initialization. Install any additional tools required by your project, such as `protoc` and the Go protobuf plugins for zRPC generation.
- Rust 1.96+ and the `wasm32-wasip2` target are required only to build the plugin from source.

The `.oiplugin` contains a WebAssembly component and is not tied to an operating system or CPU architecture. The `goctl` executable and its toolchain are installed separately on each development machine.

## Install

1. Build the `.oiplugin` package using the [source build instructions](#build-and-validate-from-source). The local package is `dist/openidea-goctl-local-unsigned.oiplugin`.
2. In OpenIDEA, open **Settings → Plugins → gear → Install Plugin from Package File…**.
3. Select the package and reload OpenIDEA if prompted.

This version ships an unsigned package, so OpenIDEA shows a warning in the capability dialog; installing from disk still works.

When replacing an already installed build with the same version, uninstall the existing plugin first. During development, remove any linked copy of this plugin before installing the package to avoid duplicate plugin IDs.

## Use

### Generate Go code from an API definition

Open or select a `.api` file in the editor or project tree, then choose **Goctl: Generate Go from API**. Choose an output directory when prompted. The selected project-tree file takes priority if one is selected. Command output and the exit status appear in the **goctl** Output channel.

### Generate a zRPC service from a proto file

Open or select a `.proto` file and choose **Goctl: Generate zRPC from Proto**. By default, `--go_out` and `--go-grpc_out` target `<proto-directory>/pb`; `--zrpc_out` targets the proto directory. The command also applies the configured naming style and template source.

### Initialize custom goctl templates

Choose **Goctl: Copy Builtin Templates to Folder** from the command palette and select a goctl home directory. The plugin runs `goctl template init --home <directory>` using the installed goctl executable. Goctl chooses its own version and category layout and preserves template files that already exist. To use the initialized templates, set **Template source** to `local` and **Template home** to the selected directory.

### Create files

Use OpenIDEA's **New File** flow to create one of the contributed templates:

- **go-zero API File**: an API skeleton with metadata, request/response types, and a service.
- **go-zero API File (empty)**: a minimal syntax and metadata skeleton.
- **go-zero gRPC Proto File**: a proto3 service skeleton for `goctl rpc protoc`.

### Navigate API types and references

Hold ⌘ and click a type name in a route or field to navigate to its declaration. On Windows/Linux, use Ctrl-click. Navigation also covers types inside slices, pointers, and arrays, and declarations imported through `import`. When multiple declarations match, OpenIDEA offers the available targets. Using the same gesture on a declaration's own name opens Find Usages with the indexed references. The declaration's gutter marker also jumps to references in the current file.

### `.api` diagnostics

Diagnostics appear while editing `.api` files. The configured **goctl version for API checks** controls version-dependent rules; for example, the missing `syntax = "vN"` warning is enabled for goctl 1.6 and later. Leave the setting empty to skip version-dependent rules while keeping version-independent checks active.

## Settings

Open **Settings → Plugins → OpenIDEA Goctl**:

| Setting | Purpose |
| --- | --- |
| Naming style | `gozero` (default), `goZero`, `go_zero`, `GoZero`, or `GOZERO`. |
| Template source | `builtin`, `local`, or `git`. |
| Local template directory | Home directory used when the source is `local`. |
| Git template repository / branch | Repository and optional branch used when the source is `git`. |
| goctl version for API checks | Version used by version-dependent `.api` diagnostics, such as `1.6.4`. |

The plugin invokes the program name `goctl` through OpenIDEA; it does not provide a setting for an arbitrary executable path. OpenIDEA asks for the `process:goctl` capability because goctl runs on the host and can execute project-specific code or write generated files.

## Build and validate from source

The repository includes the OpenIDEA plugin SDK 1.13 in `.sdk/`. The `openidea-plugin` build/check/package CLI is part of the OpenIDEA source repository, so a fresh clone of this plugin repository also needs a separate OpenIDEA checkout, or an installed `openidea-plugin` CLI.

With `openidea-plugin` already installed:

```sh
rustup target add wasm32-wasip2
openidea-plugin build .
openidea-plugin check .
openidea-plugin pack . --out dist/openidea-goctl-local-unsigned.oiplugin
openidea-plugin check dist/openidea-goctl-local-unsigned.oiplugin
```

To run the CLI from an OpenIDEA source checkout, set `OPENIDEA_DIR` to that checkout. For example, on macOS/Linux:

```sh
export OPENIDEA_DIR=/path/to/openidea
rustup target add wasm32-wasip2
cargo run --manifest-path "$OPENIDEA_DIR/Cargo.toml" -p ide-host --bin openidea-plugin -- build .
cargo run --manifest-path "$OPENIDEA_DIR/Cargo.toml" -p ide-host --bin openidea-plugin -- check .
cargo run --manifest-path "$OPENIDEA_DIR/Cargo.toml" -p ide-host --bin openidea-plugin -- pack . --out dist/openidea-goctl-local-unsigned.oiplugin
```

Use PowerShell syntax for the environment variable on Windows:

```powershell
$env:OPENIDEA_DIR = 'C:\path\to\openidea'
cargo run --manifest-path "$env:OPENIDEA_DIR/Cargo.toml" -p ide-host --bin openidea-plugin -- build .
```

For local development, `openidea-plugin link .` registers the repository folder with OpenIDEA. Refresh **Settings → Plugins** after rebuilding. Before publishing a release, validate the SDK and `engines.openidea` declaration against the oldest OpenIDEA version the release will support.

## License

This project is licensed under the [MIT License](LICENSE).
