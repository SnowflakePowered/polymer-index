# Polymer plugin package index

## Host compatibility

In `plugin.toml`, list the host identifiers that the plugin supports under `[plugin]`.
Each entry must match the `osIdentifier` exported by `polymer:sys` exactly.

```toml
[plugin]
targets = ["win-x64", "macos-arm64", "linux-x64"]
```

Omit `targets` to allow every host. An empty list allows none. The index reads
this field from the `plugin.toml` in each directory listed in `Polymer.toml`.
The plugin manager filters the published listings, and the loader checks the
manifest in each installed archive or unpacked directory.
