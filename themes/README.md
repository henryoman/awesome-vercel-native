# Native SDK Themes

Browse the complete collection visually in the [Native SDK Theme Gallery](https://nativesdkthemes.vercel.app).

Native SDK exposes two built-in theme names in `app.json`, `house` and `geist`.

```json
{
  "$schema": "https://raw.githubusercontent.com/vercel-labs/native/main/apps/schema/public/app/v1.json",
  "id": "com.example.app",
  "name": "example",
  "version": "0.1.0",
  "theme": "geist"
}
```

For TypeScript cores, the SDK's [theming guide](https://native-sdk.dev/docs/theming) covers model-driven built-in theme selection and accent overrides. The community packs here are Zig modules that export `designTokens(color_scheme, contrast)` for apps that supply their own design tokens.

## Install

Run the [installer](../scripts/install-theme.sh) from a Zig-core app's root to copy the packs into `src/themes/` for import from the app's Zig entry point.

```sh
curl -fsSL https://raw.githubusercontent.com/henryoman/awesome-vercel-native/main/scripts/install-theme.sh | sh -s -- all src/themes
```

Or install one theme:

```sh
curl -fsSL https://raw.githubusercontent.com/henryoman/awesome-vercel-native/main/scripts/install-theme.sh | sh -s -- graphite src/themes
```

Import the pack in `src/main.zig` and supply its tokens in the existing `UiApp` options:

```zig
const graphite = @import("themes/graphite.zig");

// In the UiApp options:
.tokens = graphite.designTokens(.light, .standard),
```

This example selects fixed light tokens. To follow runtime appearance, use `tokens_fn` with the current scheme and contrast from your app model. See the [theme-pack specification](SPEC.md) for the module interface.

## Packs

- [House](house.zig) - the default built-in token set.
- [Geist](geist.zig) - the built-in Geist token set.
- [Cobalt](cobalt.zig) - a blue-accent example extending `house`.
- [Graphite](graphite.zig) - a dense neutral example extending `geist`.
- [Solarized](solarized.zig) - classic low-contrast warm/cyan theme pack.
- [Dracula](dracula.zig) - purple-accent editor theme with bright semantic colors.
- [Gruvbox](gruvbox.zig) - retro warm theme with earthy semantic hues.
- [Nord](nord.zig) - cool arctic theme with blue-gray surfaces.
- [Monokai](monokai.zig) - high-energy classic editor palette with green and cyan accents.
- [One Dark](one_dark.zig) - Atom-style neutral dark theme with blue accents.
- [Tokyo Night](tokyo_night.zig) - deep blue editor theme with vivid syntax-inspired hues.
- [Catppuccin](catppuccin.zig) - soft pastel theme with Latte/Mocha-style light and dark palettes.
- [Rose Pine](rose_pine.zig) - muted rose and pine palette with soft rounded surfaces.
- [GitHub](github.zig) - familiar GitHub-style light and dark UI palette.
