# `@expo/metro-file-map@58.0.7` + Bun `globalStore = true` Repro

Minimal reproduction for `@expo/metro-file-map@58.0.7` breaking `package.json` `exports` resolution when Bun's isolated linker + `globalStore = true` creates symlinks under `node_modules/.bun/*` pointing outside the project root (`~/.bun/install/cache/links/...`).

## Reproduce

```bash
bun install
bun run export:ios
```

### Actual (`@expo/metro-file-map@58.0.7`)

Metro logs `invalid package.json configuration` warnings (with duplicated path segments such as `.../node_modules/expo/node_modules/expo/dom/global.js`) and fails with:

```
Unable to resolve "expo/dom/global" from "App.js"
```

### Expected / Workaround (`@expo/metro-file-map@58.0.6`)

Add to `package.json`:

```json
"overrides": {
  "@expo/metro-file-map": "58.0.6"
}
```

Then run:

```bash
bun install
bun run export:ios
```

The bundle succeeds with 0 warnings.
