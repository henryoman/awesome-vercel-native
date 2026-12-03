# Theme Pack Spec

A community theme pack is a Zig module that imports `native_sdk` and exposes one function.

```zig
const native_sdk = @import("native_sdk");
const canvas = native_sdk.canvas;

pub fn designTokens(
    color_scheme: canvas.ColorScheme,
    contrast: canvas.ColorContrast,
) canvas.DesignTokens {
    return canvas.DesignTokens.themeWithOverrides(.{
        .color_scheme = color_scheme,
        .contrast = contrast,
        .pack = .house,
    }, .{
        .colors = .{
            .accent = canvas.Color.rgb8(21, 94, 239),
            .accent_text = canvas.Color.rgb8(255, 255, 255),
            .focus_ring = canvas.Color.rgb8(21, 94, 239),
        },
        .radius = .{ .sm = 6, .md = 6, .lg = 8, .xl = 12 },
    });
}
```

## Integration

Use a lowercase filename such as `graphite.zig` and place the module where the Zig app can import it. The [installation example](README.md#install) uses `src/themes/`.

Use `UiApp`'s `tokens` option for a fixed `DesignTokens` value, or `tokens_fn` for a function that derives tokens from the app model. The `tokens_fn` callback can pass the model's current color scheme and contrast to `designTokens`. The [SDK theming guide](https://native-sdk.dev/docs/theming#authoring-a-full-design-system) documents how those options interact with built-in theme settings and runtime-supplied metrics.

The manifest's `theme` field selects a built-in pack by name. The [app schema](https://github.com/vercel-labs/native/blob/main/apps/schema/public/app/v1.json) lists the accepted values, `house` and `geist`.

## Validation

Return complete design tokens for light and dark appearance at both standard and high contrast. Check text, focus indicators, and control boundaries in each mode. For app-specific regression coverage, render a reference screen with fixed fonts and scale, review the captures, and pin the render signature.
