# Native SDK Theme Gallery

A tiny Svelte gallery for the theme modules in `../../themes`.

```sh
npm install
npm run dev
```

Copy every pack into a Zig-core app's `src/themes/` directory:

```sh
curl -fsSL https://raw.githubusercontent.com/henryoman/awesome-vercel-native/main/scripts/install-theme.sh | sh -s -- all src/themes
```

Follow the [theme guide](../../themes/README.md) to import a pack and supply its tokens to your app.
