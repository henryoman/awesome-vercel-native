<p align="center">
  <img src="assets/nativesdkawesomelist.png" alt="Vercel Native SDK Awesome List" width="100%">
</p>

<p align="center">
  <a href="https://awesome.re"><img src="https://awesome.re/badge.svg" alt="Awesome"></a>
</p>

> A community-curated collection of apps, examples, themes, and tools built with Native SDK, an open-source project from [Vercel Labs](https://github.com/vercel-labs).

[Native SDK](https://native-sdk.dev) is Vercel Labs' experimental toolkit for building native desktop apps. It compiles TypeScript app cores and declarative `.native` views into native executables, with Zig cores and embedded WebViews as supported alternatives. Desktop support spans macOS, Linux, and Windows, with experimental iOS and Android embedding.

## Contents

- [Official](#official)
- [Libraries & Packages](#libraries--packages)
- [Framework Integrations](#framework-integrations)
- [Apps](#apps)
- [Examples](#examples)
- [Skills](#skills)
- [Tooling](#tooling)

## Official

- [App Manifest Schema](https://github.com/vercel-labs/native/blob/main/apps/schema/public/app/v1.json) - Versioned JSON Schema for validating `app.json` and enabling editor completion.
- [App Model](https://native-sdk.dev/docs/app-model) - Model, message, update, effect, and hot-reload architecture for Native SDK apps.
- [Automation](https://native-sdk.dev/docs/automation) - Drive running apps, inspect accessibility snapshots, capture screenshots, and record sessions for replay.
- [Changelog](https://github.com/vercel-labs/native/blob/main/CHANGELOG.md) - Version-by-version record of Native SDK features, component additions, fixes, and migration notes.
- [Code Signing](https://native-sdk.dev/docs/packaging/signing) - Sign macOS app bundles and DMGs with Developer ID, then notarize, staple, and validate release artifacts.
- [Config](https://native-sdk.dev/docs/app-zon) - Schema-backed `app.json` manifest reference for metadata, permissions, capabilities, windows, packaging, security, and the supported `app.zon` compatibility format.
- [Introduction](https://native-sdk.dev/docs/introduction) - Overview of the SDK's compiled app architecture, native rendering, and authoring model.
- [Keyboard Shortcuts](https://native-sdk.dev/docs/keyboard-shortcuts) - Window-scoped and global shortcuts, including press and release events for hold-to-talk interactions.
- [Native SDK](https://github.com/vercel-labs/native#readme) - Source repository for the Vercel Labs Native SDK.
- [Native UI](https://native-sdk.dev/docs/native-ui) - Author `.native` views with layout, bindings, events, templates, and reusable components.
- [Packaging](https://native-sdk.dev/docs/packaging) - Build distributable desktop bundles and installers with app assets and platform metadata.
- [Platform Support](https://native-sdk.dev/docs/platform-support) - Current macOS, Linux, Windows, iOS, and Android host, rendering, input, WebView, packaging, and verification support matrix.
- [Quick Start](https://native-sdk.dev/docs/quick-start) - Install the CLI, create an app, run it locally, and build it.
- [Releases](https://github.com/vercel-labs/native/releases) - Tagged SDK releases with release notes and platform downloads.
- [ScriptC](https://github.com/vercel-labs/scriptc#readme) - Vercel Labs compiler used by Native SDK to turn supported TypeScript cores and services into native code without shipping Node or a JavaScript engine.
- [Testing](https://native-sdk.dev/docs/testing) - Test compiled TypeScript apps through isolated native processes, fake effects, model and accessibility assertions, and replay.
- [Testing in CI](https://native-sdk.dev/docs/testing/ci) - Run headless app tests and add native-host checks for input, accessibility, and screenshots.
- [Theming](https://native-sdk.dev/docs/theming) - Select built-in themes and customize colors, typography, spacing, and control styles through design tokens.
- [TypeScript Cores](https://native-sdk.dev/docs/typescript) - TypeScript app-core subset, effects, subscriptions, and the Node-based development loop.
- [TypeScript Services](https://native-sdk.dev/docs/typescript/services) - Static-tier TypeScript services for filesystem, parsing, and other work outside the deterministic app core.
- [Updates](https://native-sdk.dev/docs/updates) - Native macOS update feeds, Ed25519 signing, atomic installation, rollback, and updater packaging.

## Libraries & Packages

- [`@native-sdk/core`](https://github.com/vercel-labs/native/tree/main/packages/core#readme) - Official TypeScript authoring package containing the app-core checker, compiler surface, and SDK modules for Native SDK applications.
- [Building Components](https://native-sdk.dev/docs/building-components) - Compose, import, and eject reusable Native markup components with arguments, slots, and design tokens.
- [Component Catalog](https://native-sdk.dev/docs/components) - Official catalog of built-in controls and component families with markup examples, attribute references, and rendered previews.
- [Media Surface](https://native-sdk.dev/docs/components/media-surface) - Component for presenting externally produced RGBA textures such as video, camera, or custom-renderer frames through a model-bound surface ID.
- [Native SDK Packages](https://native-sdk.dev/docs/packages) - Npm package and CLI distribution for the SDK, including platform-specific binaries and the bundled SDK source.
- [Tooltip](https://native-sdk.dev/docs/components/tooltip) - Runtime-managed anchored tooltip with hover intent, keyboard-focus behavior, configurable delay, and deterministic automation support.
- [TypeScript Package Compatibility](https://native-sdk.dev/docs/typescript/packages) - Use library code through compiled services, WebView frontends, subprocesses, or compatible local core modules.
- [Weaver](https://github.com/unmde/weaver#readme) - Pre-alpha Windows and macOS desktop-widget platform with a TSX authoring SDK, CLI, Zig and QuickJS runtime, and a maintained Native SDK fork for transparent desktop surfaces.
- [Zogien's Native SDK Fork](https://github.com/zogien/native#readme) - Maintained Native SDK fork published as `@zogien/native-sdk`, with desktop app handoff, process lifecycle, and packaging extensions.
- [Zot for Native SDK](https://github.com/patriceckhart/zot-native-sdk/tree/main/packages/native-sdk#readme) - TypeScript adapter for driving the Zot agent runtime through line-framed Native SDK subprocess effects that can be recorded and replayed.

## Framework Integrations

Native SDK can host an existing web frontend in a WebView and expose native capabilities to it through a JavaScript bridge.

- [Android Example](https://github.com/vercel-labs/native/tree/main/examples/android#readme) - Android host using Kotlin, a `SurfaceView`, JNI, and the Native SDK C ABI for lifecycle, input, accessibility, and rendering.
- [Embedded App](https://native-sdk.dev/docs/embed) - Embed Native SDK applications and rendering surfaces inside platform-owned mobile or desktop hosts through the C ABI.
- [Frontend Integration](https://native-sdk.dev/docs/frontend) - Connect an existing web frontend to a Native SDK app, with development-server and packaged-asset configuration.
- [iOS Example](https://github.com/vercel-labs/native/tree/main/examples/ios#readme) - UIKit and Swift host using a Native SDK static library and C ABI for lifecycle, viewport, input, accessibility, and rendering.
- [JavaScript Bridge](https://native-sdk.dev/docs/bridge) - Connect a WebView frontend to Zig handlers with JSON messages, origin policies, and native permissions.
- [Next.js Example](https://github.com/vercel-labs/native/tree/main/examples/next#readme) - Native SDK shell around a Next.js frontend.
- [React Example](https://github.com/vercel-labs/native/tree/main/examples/react#readme) - Native SDK shell around a React frontend.
- [Svelte Example](https://github.com/vercel-labs/native/tree/main/examples/svelte#readme) - Native SDK shell around a Svelte frontend.
- [Swift Toolchain Proof](https://github.com/vercel-labs/native/tree/main/tests/swift-toolchain-proof#readme) - Upstream macOS fixture that links app-owned Swift and embeds an `NSHostingView` through a C ABI.
- [Vite Integration](https://native-sdk.dev/docs/frontend#framework-recipes) - Official recipe for connecting a Vite development server to a Native SDK WebView.
- [Vue Example](https://github.com/vercel-labs/native/tree/main/examples/vue#readme) - Native SDK shell around a Vue frontend.
- [Web Engines](https://native-sdk.dev/docs/web-engines) - Configure WKWebView, WebKitGTK, or WebView2 through the system engine, or bundle Chromium with CEF on macOS.
- [WebViews](https://native-sdk.dev/docs/webviews) - Embed and compose WebView surfaces alongside native UI.

## Apps

- [Agent-Farm](https://github.com/jasonkneen/Agent-Farm-Web-Desktop/tree/main/desktop#readme) - macOS AI-agent control plane with a Native SDK and Zig shell around a React workspace for local and remote agent silos, provider routes, and streamed sessions.
- [AI Souls](https://github.com/gkurt/ai-souls#readme) - Cross-platform coding-agent event overlays rendered with Native SDK native views and GPU surfaces, with a CLI and Claude Code hook installer.
- [Artemis](https://github.com/boydvoid/artemis#readme) - Early macOS and Linux database browser for PostgreSQL and SQLite using a Native SDK WebView shell, Zig-native database drivers, and a React data grid.
- [Audiobook Maker](https://github.com/lichen0114/audiobook-maker/tree/main/desktop#readme) - Native macOS audiobook generation app for a Kokoro TTS backend using Native SDK markup, Zig state, native file picking, and bundled Python, MLX, FFmpeg, and espeak runtime dependencies.
- [Bento](https://github.com/danielpang/bento/tree/main/apps/mac#readme) - Native macOS board for coordinating coding-agent pipelines, authored with a TypeScript core and Native markup and backed by the Bento CLI and API.
- [Blocks for Developers](https://github.com/rpbarreira/blocks-for-developers#readme) - Menu-bar app for macOS that indexes local Git activity for search and chat, using Native markup, Zig, and the SDK's SQLite store.
- [Bookmark AI](https://github.com/Tarachand-Gupta/bookmark-ai/tree/main/apps/desktop#readme) - Companion app for a self-hostable bookmark library, using Native markup and Zig to browse and add bookmarks on macOS.
- [Chessboard](https://github.com/hxddh/chessboard#readme) - macOS and Windows chess app using a Native SDK WebView shell, canvas rendering, Stockfish, lessons, puzzles, game analysis, and PGN workflows.
- [Chutes E2EE Native SDK Proof](https://github.com/alex-drocks/chutes-e2ee-chat-nativesdk#readme) - Native-rendered proof app for encrypted Chutes.ai chat requests using Zig, Native markup, `fx.fetch`, and Native SDK automation.
- [CodeSurf](https://github.com/jasonkneen/codesurf/tree/main/desktop#readme) - macOS and Linux Native SDK WebView shell for a React coding workspace, with packaged Node sidecars, a loopback terminal gateway, native dialogs, and restricted bridge commands.
- [Compressor](https://github.com/sonnylazuardi/compressor#readme) - Image compressor for macOS and Windows using Native markup, Zig state, native file dialogs, drag and drop, and Bun-powered WebP encoding.
- [Docyrus Open IDE](https://github.com/Kivacore/kiva-open-ide#readme) - Code workspace for macOS with Native SDK pane chrome, Markdown and image previews, PTY terminals, a file explorer, and an embedded Monaco editor.
- [Faku](https://github.com/keejkrej/faku#readme) - macOS and Linux coding-agent desktop client using Native markup, a Zig core, native GPU rendering, and current `app.json` configuration for Vercel fx, Waku, and ACP-compatible providers.
- [GIFBin](https://github.com/henryoman/gifbin#readme) - Native GIF creation app using a Native SDK GPU surface, canvas widgets, Zig state, drag and drop, native dialogs, image decoding, and GIF export.
- [Goban](https://github.com/hxddh/goban#readme) - macOS and Windows Gomoku app using a Native SDK WebView shell and canvas rendering, with AI play, tactical exercises, analysis, and SGF import and export.
- [Goose (Honk300)](https://github.com/RealEmmettS/goose/tree/main/settings#readme) - Desktop pet with a Native SDK and Zig settings app for appearance, behavior, permissions, and updates on macOS, Linux, and Windows.
- [Hyper Term](https://github.com/phodal/hyper-term#readme) - macOS-first terminal and coding-agent workspace using Native SDK for native chrome, a Rust-owned PTY bridge, and an anchored system WebView for terminal rendering.
- [Inbox Zero Mail](https://github.com/inbox-zero/inbox-zero-mail/tree/main/NativeApp#readme) - Cross-platform Gmail and Outlook client rendered with Native SDK and Zig, with OAuth, native multi-window composition, search, message actions, and deterministic tests.
- [Jaro](https://github.com/AdamGera/Jaro#readme) - Offline dictation, meeting recording, and transcription app using Native SDK WebView hosts for macOS and Linux, with a documented Windows port.
- [Lavalamp](https://github.com/root-daemon/lavalamp-rewritten#readme) - Local AI coding assistant with a Native SDK desktop client for sessions, streamed conversations, tool results, permissions, questions, and composer workflows.
- [Lumiveo](https://github.com/fujahgabriel/Lumiveo#readme) - macOS app-demo video editor using a Native SDK Zig and WebView shell, React and Remotion editing, native dialogs, and a bundled local worker.
- [Maat](https://github.com/lzitser23/maat#readme) - Local-first macOS and Windows visual asset manager using Native SDK, Zig, React, SQLite, native file operations, and a system WebView.
- [Mac Cleaner](https://github.com/jellydn/mac-cleaner#readme) - Native macOS cleaner dashboard using Native SDK markup and Zig to run Mole status, cleanup, optimization, purge, and history commands.
- [MDitor](https://github.com/mejiasd3v/mditor#readme) - Native macOS Markdown editor and viewer using Native SDK and Zig for a GPU-rendered split editor and preview with GFM, LaTeX math, Mermaid diagrams, and file associations.
- [mdv](https://github.com/Sunseeker/md-viewer#readme) - Minimal macOS Markdown viewer using a Native SDK and Zig shell with a system WebView, live reload, syntax highlighting, Mermaid diagrams, and Finder file associations.
- [MetaWork](https://github.com/metask-ai/metawork#readme) - Coding-agent workspace for macOS and Windows with task history, approvals, and resumable sessions, using a maintained Native SDK fork for its desktop host.
- [Mousemove](https://github.com/wjx/mousemove#readme) - Native Windows mouse activity utility using Native SDK canvas rendering, raw input handling, background timers, and a click-through desktop overlay.
- [Notary](https://github.com/zig-nostr/notary#readme) - Nostr remote signer for macOS with a Native SDK approval interface and an isolated signing daemon, formerly called Signet.
- [Oars](https://github.com/onyedikachi-david/oars#readme) - Server administration workspace for macOS and Linux with a Native SDK WebView shell, React frontend, Zig core, and SSH-backed terminals, files, and monitoring.
- [OCPP DebugKit Studio](https://github.com/ocpp-debugkit/studio#readme) - Early-stage native OCPP charging-session debugger built with Zig and Native SDK, with macOS/Linux CI and automation-driven smoke testing.
- [openbar2000](https://github.com/atresnjo/openbar2000#readme) - Native macOS audio player using Native SDK markup and TypeScript core logic with local-file playback, Spotify integration, keyboard controls, and a bundled Rust helper.
- [Petdex Desktop](https://github.com/crafter-station/petdex/tree/main/packages/petdex-desktop-native#readme) - Native desktop-pet renderer using Native SDK, atlas-backed animation, model-driven pet states, and automation-based screenshot testing without a WebView or sidecar.
- [Plaza](https://github.com/zig-nostr/plaza#readme) - Fast, local-first Nostr client built with Zig and Native SDK, with native-rendered feeds, profiles, relays, search, and cross-platform CI.
- [Press](https://github.com/Lulzx/press#readme) - Native macOS video compressor using Native SDK, Zig, drag and drop, file dialogs, live FFmpeg progress, and quality presets.
- [Project Orbit](https://github.com/Tarachand-Gupta/project-orbit#readme) - AI sandbox game shipping a macOS and Linux desktop shell built with Native SDK, a system WebView, and a Zig bridge.
- [Qrcode](https://github.com/doubleyeh/qrcode#readme) - Native Windows QR-code generator using a Native SDK and Zig shell with a WebView2-rendered interface.
- [Shriflow](https://github.com/shrix1/shriflow#readme) - Native macOS push-to-talk dictation app using Native SDK markup and Zig with local or cloud transcription, LLM cleanup, global text injection, and a recording HUD.
- [SkillManager](https://github.com/TudorAndrei/SkillManager#readme) - macOS and Linux agent-skill manager using Native SDK, Zig bridge commands, and a React WebView to discover, install, update, and remove skills.
- [SUB/WAVE Desktop](https://github.com/getsubwave/subwave-desktop#readme) - Cross-platform Native SDK internet-radio player with stream playback, station data, spectrum visualization, tray controls, and a mini-player window.
- [Superchat](https://github.com/sscode/superchat#readme) - Local-first macOS chat workspace for OpenRouter and Codex, with a Native SDK and Zig interface and SQLite conversation history.
- [Threads Analytics Desktop](https://github.com/ridemountainpig/threads-analytics/tree/main/desktop#readme) - Apple silicon macOS app that packages a Threads analytics dashboard in a Native SDK WebView and stores data locally in SQLite.
- [Timex](https://github.com/nealpro/timex#readme) - Native project timer and scheduler using a Native SDK interface, Zig, SQLite, macOS notifications, and a companion MCP server for coding-agent control.
- [Token Tach](https://github.com/phall1/token-tach#readme) - Native macOS menu bar app for AI coding-agent token usage using Native SDK, Zig, Metal rendering, local ledger tailing, and a vendored Native SDK fork for popover and status-item support.
- [Video Transcribe](https://github.com/stevederico/video-transcribe-mac#readme) - Native macOS transcription app using Native SDK markup and a TypeScript core with local whisper.cpp and optional xAI speech-to-text backends.
- [Widgoal](https://github.com/eyadhammouda/widgoal#readme) - Native macOS football score widget using Native SDK native views, a Metal GPU surface, ESPN score data, league and team following, and live menu bar updates.

## Examples

- [AgentCord Native Prototype](https://github.com/preschian/agentcord/tree/main/native#readme) - Windows-first Native SDK prototype for Discord Rich Presence, coding-agent session detection, usage reporting, and a tray-driven status interface.
- [Browser](https://github.com/vercel-labs/native/tree/main/examples/browser#readme) - Layered-WebView browser example with isolated page content, app-owned navigation controls, explicit security policy, and system or Chromium engine support.
- [Build Cleaner Native](https://github.com/jasonkneen/build-cleaner/tree/main/examples/native-cleaner#readme) - Native SDK system-WebView wrapper around a Rust disk-scanning CLI, demonstrating loopback-only integration, live progress, and guarded deletion.
- [Calculator](https://github.com/vercel-labs/native/tree/main/examples/calculator#readme) - Small native UI app with markup, keyboard input, chrome shortcuts, and theming.
- [Canvas Preview](https://github.com/vercel-labs/native/tree/main/examples/canvas-preview#readme) - Mixed native canvas and WebView panes in one window.
- [Capabilities](https://github.com/vercel-labs/native/tree/main/examples/capabilities#readme) - Guarded native services for notifications, clipboard, credentials, dialogs, file drops, URL schemes, file associations, and platform support discovery.
- [Channel Monitor](https://github.com/vercel-labs/native/tree/main/examples/channel-monitor#readme) - Native-rendered monitor demonstrating external-source channels, worker-thread delivery, back-pressure, and replay-safe shutdown.
- [Chatbot](https://github.com/vercel-labs/native/tree/main/examples/chatbot#readme) - TypeScript and Native markup chat client demonstrating streaming Vercel AI Gateway requests, text editing, environment messages, and deterministic replay.
- [Code Editor](https://github.com/vercel-labs/native/tree/main/examples/code-editor#readme) - Native code editor demonstrating a platform folder picker, bounded filesystem tree, independent windows, and syntax-highlighted source editing.
- [Code Workbench](https://github.com/vercel-labs/native/tree/main/examples/code-workbench#readme) - TypeScript and Native markup example with independent source editors, IME composition, per-editor undo, and model-driven diff annotations.
- [Command App](https://github.com/vercel-labs/native/tree/main/examples/command-app#readme) - One command routed consistently through a native toolbar, app menu, tray menu, keyboard shortcut, and trusted WebView bridge.
- [Deck](https://github.com/vercel-labs/native/tree/main/examples/deck#readme) - Custom-skinned two-window audio deck demonstrating model-declared windows, native playback, registered fonts and icons, deterministic animation, and custom chrome.
- [Draqun Native Shell](https://github.com/Mopsgamer/draqun/tree/main/native#readme) - Zig and Native SDK WebView client for a separately running Go web app, with an allowlisted origin and documented desktop and experimental mobile targets.
- [Effects Probe](https://github.com/vercel-labs/native/tree/main/examples/effects-probe#readme) - Focused exercise of spawn, fetch, filesystem, cancellation, worker-wake, and result-delivery effects.
- [Feed](https://github.com/vercel-labs/native/tree/main/examples/feed#readme) - Native-rendered 100,000-row feed demonstrating windowed list virtualization and runtime-owned scrolling.
- [Gesture Lab](https://github.com/vercel-labs/native/tree/main/examples/hold-policy#readme) - TypeScript and Native markup example of press-and-hold, secondary activation, disabled controls, and interaction replay.
- [GPU Components](https://github.com/vercel-labs/native/tree/main/examples/gpu-components#readme) - Interactive Native UI specimens demonstrating component composition, disclosure trees, anchored menus, and controlled state.
- [GPU Dashboard](https://github.com/vercel-labs/native/tree/main/examples/gpu-dashboard#readme) - Dense native dashboard UI with GPU-rendered widgets.
- [GPU Surface](https://github.com/vercel-labs/native/tree/main/examples/gpu-surface#readme) - Metal-backed GPU surface composed beside native controls and WebView content.
- [Habits](https://github.com/vercel-labs/native/tree/main/examples/habits#readme) - TypeScript habit tracker demonstrating keyed rows, filtering, streaks, and recorded replay.
- [Hello Native](https://github.com/qiuzhanghua/hello-native#readme) - Focused native-rendered counter example using Native SDK markup, a Zig model and update loop, GPU surfaces, hot reload, and UI tests.
- [Hello WebView](https://github.com/vercel-labs/native/tree/main/examples/hello#readme) - Minimal system WebView shell demonstrating inline HTML and manual SDK build wiring.
- [Hitchhiker](https://github.com/dakdevs/hitchhiker#readme) - Work-in-progress macOS browser framework that embeds Native SDK in a Chromium-owned window and demonstrates replaceable interfaces and isolated plugins.
- [Kanban](https://github.com/vercel-labs/native/tree/main/examples/kanban#readme) - TypeScript board demonstrating reusable Native markup components, keyed drag-and-drop cards, and host file drops.
- [Markdown Viewer](https://github.com/vercel-labs/native/tree/main/examples/markdown-viewer#readme) - Native editor and preview demonstrating file effects, recent-file persistence, controlled scrolling, system appearance, and markup rendering.
- [Menu Bar](https://github.com/vercel-labs/native/tree/main/examples/menu-bar#readme) - TypeScript and Native markup example for accessory startup, model-driven status items, hide-to-tray lifecycle, commands, and persisted state.
- [Mobile Canvas](https://github.com/vercel-labs/native/tree/main/examples/mobile-canvas) - Static-library canvas app consumed by the Native SDK iOS and Android embedding hosts.
- [Mobile Shell](https://github.com/vercel-labs/native/tree/main/examples/mobile-shell#readme) - Shared mobile-shell metadata for native UIKit and Android headers, commands, WebView workspaces, keyboard handling, and lifecycle forwarding.
- [Multiplex GameCube Client](https://github.com/AugusDogus/multiplex/tree/main/apps/gamecube#readme) - Experimental Plex playback client demonstrating a Native SDK TypeScript and markup interface on a GameCube homebrew runtime.
- [Native Panels](https://github.com/vercel-labs/native/tree/main/examples/native-panels#readme) - Native split panels and stacked controls composed around WebView content.
- [Native Shell](https://github.com/vercel-labs/native/tree/main/examples/native-shell#readme) - Native toolbar, sidebar, title accessory, and status bar around a WebView workspace with shared commands and child-window control.
- [Notes](https://github.com/vercel-labs/native/tree/main/examples/notes#readme) - Persistence example with effects, restore on boot, dialogs, and search.
- [Official Examples](https://github.com/vercel-labs/native/tree/main/examples#readme) - Native SDK examples covering native UI, WebViews, framework shells, GPU surfaces, mobile embedding, and platform capabilities.
- [Palette Studio](https://github.com/vercel-labs/native/tree/main/examples/theme-policy#readme) - TypeScript and Native markup example of model-owned themes, manifest accent inheritance, and system appearance.
- [Pipeline](https://github.com/vercel-labs/native/tree/main/examples/pipeline#readme) - TypeScript example of a model-driven stepper and interactive timeline with keyed reordering, keyboard input, and replay tests.
- [PULSE](https://github.com/dirnbauer/webconsulting-typo3-lab/tree/main/apps/news-native-studio#readme) - Native-rendered TYPO3 editorial-cockpit prototype using Zig and Native markup to demonstrate newsroom workflows, context menus, command navigation, and deterministic UI tests without a WebView.
- [Record Store](https://github.com/vercel-labs/native/tree/main/examples/record-store#readme) - TypeScript and Native markup example demonstrating capability-gated records, prefix reads, atomic seeding, updates, and deletes.
- [Relational Notes](https://github.com/vercel-labs/native/tree/main/examples/relational-notes#readme) - SQLite example demonstrating append-only migrations, checked SQL, generated typed queries, atomic writes, FTS5, and live queries.
- [Service Feed Reader](https://github.com/vercel-labs/native/tree/main/examples/service-feed-reader#readme) - TypeScript example demonstrating `Cmd.fetch`, a generated `@native-sdk/services` parser client, typed records, and replay without the network or service process.
- [Soundboard](https://github.com/vercel-labs/native/tree/main/examples/soundboard#readme) - TypeScript and Native markup music player demonstrating audio effects, subscriptions, cover art, search, native context menus, and adaptive layout.
- [Split Collapse](https://github.com/vercel-labs/native/tree/main/examples/split-collapse#readme) - Official native-rendered example comparing runtime, markup-declared, and manual pane-collapse animation while measuring frame pacing and optional WebView reflow.
- [Stream Desk](https://github.com/vercel-labs/native/tree/main/examples/stream-policy#readme) - TypeScript and Native markup example that routes subprocess output and streamed HTTP responses into the model, with cancellation and replay.
- [System Monitor](https://github.com/vercel-labs/native/tree/main/examples/system-monitor#readme) - TypeScript and Native markup system monitor demonstrating subprocess effects, timers, byte parsing, native charts and tables, and confirmation flows.
- [Terminal](https://github.com/vercel-labs/native/tree/main/examples/terminal#readme) - Recordable native terminal using PTY effects, libghostty-vt, canvas-rendered text, selection, scrollback, and byte-identical offline replay.
- [Typography](https://github.com/vercel-labs/native/tree/main/examples/typography#readme) - TypeScript and Native markup example of model-derived design tokens, paragraph alignment, styled text, and a bundled font.
- [UI Inbox](https://github.com/vercel-labs/native/tree/main/examples/ui-inbox#readme) - TypeScript task inbox demonstrating keyed Native markup rows, UTF-8 editing and composition, native context menus, and a mobile embed build.
- [Video Player](https://github.com/vercel-labs/native/tree/main/examples/video-player#readme) - Native media example demonstrating declarative video playback, custom transport controls, media-surface textures, and replayable transport events.
- [Voice Memo](https://github.com/vercel-labs/native/tree/main/examples/voice-memo#readme) - TypeScript-core recorder demonstrating microphone or system-audio capture, live input levels, PCM WAV export, and playback on macOS and Windows.
- [WebView](https://github.com/vercel-labs/native/tree/main/examples/webview#readme) - Inline-HTML shell demonstrating bridge commands, window management, automation, and system or Chromium WebView engines.
- [Workbench](https://github.com/vercel-labs/native/tree/main/examples/workbench#readme) - Resizable terminal-and-browser workspace demonstrating the runtime terminal component, PTY effects, WebView anchoring, and recorded-session replay.
- [Workspace Panels](https://github.com/vercel-labs/native/tree/main/examples/window-policy#readme) - TypeScript and Native markup example of model-declared secondary windows, shared state, stable window identity, and close actions.
- [Writing Desk](https://github.com/vercel-labs/native/tree/main/examples/text-policy#readme) - Text editing example using the SDK's UTF-8 editor state for multiline input, selection, keyboard shortcuts, and IME composition.
- [∅M〇ᶻ Native Biu Demo](https://github.com/mindon/native-biu-demo#readme) - Minimal zero-config Native SDK demo using `.native` markup, Zig state, hot reload, testing, and the Biu/Bun ecosystem.

## Skills

- [Automation](https://github.com/vercel-labs/native/blob/main/skill-data/automation/SKILL.md) - Guidance for driving running apps, taking snapshots and screenshots, and using record/replay automation.
- [Core](https://github.com/vercel-labs/native/blob/main/skill-data/core/SKILL.md) - Shared runtime, manifest, WebView, security, capability, packaging, and debugging guidance for Native SDK apps.
- [Native SDK](https://github.com/vercel-labs/native/blob/main/skills/native-sdk/SKILL.md) - Official discovery skill that teaches coding agents to load version-matched Native SDK guidance from the CLI.
- [Native UI](https://github.com/vercel-labs/native/blob/main/skill-data/native-ui/SKILL.md) - Guidance for authoring and testing Native markup views, widgets, bindings, layout, and messages.
- [TypeScript Core](https://github.com/vercel-labs/native/blob/main/skill-data/ts-core/SKILL.md) - Guidance for TypeScript app cores, effects, subscriptions, byte-oriented text, and the deterministic subset.
- [TypeScript Services](https://github.com/vercel-labs/native/blob/main/skill-data/ts-services/SKILL.md) - Guidance for static-tier TypeScript services, generated clients, contracts, and service-process boundaries.
- [Zig](https://github.com/vercel-labs/native/blob/main/skill-data/zig/SKILL.md) - Guidance for Native SDK Zig cores, runtime extensions, and Zig 0.16 compatibility.

## Tooling

- [Debugging](https://native-sdk.dev/docs/debugging) - Diagnose Native SDK build and runtime issues with CLI diagnostics, logs, and automation snapshots.
- [Harness GUI](https://github.com/Morphicai/harness-gui#readme) - Human-interaction SDK and MCP server with a packaged Native SDK shell for notifications, approvals, structured forms, tray behavior, and secrets that stay outside model context.
- [mise for Native SDK](https://github.com/jdx/mise/blob/main/registry/native-sdk.toml) - Install and pin the Native SDK CLI on Linux, macOS, and Windows through mise's `native-sdk` registry entry.
- [Native Markup Extension](https://github.com/vercel-labs/native/tree/main/editors/native-markup#readme) - VS Code extension, TextMate grammar, and language-server setup for `.native` markup.
- [Native SDK CLI](https://native-sdk.dev/docs/cli) - Commands for initializing, developing, checking, testing, building, packaging, and automating apps.
- [Themes](https://github.com/henryoman/awesome-vercel-native/tree/main/themes#readme) - Browse Native SDK themes, open the visual gallery, install packs, and read the theme-pack specification.
- [Tree-sitter Native](https://github.com/alvgaona/tree-sitter-native#readme) - MIT-licensed Tree-sitter grammar for Native SDK `.native` markup, with fixtures tracked against the SDK validator.
- [Zed Native SDK](https://github.com/alvgaona/zed-native-sdk#readme) - MIT-licensed Zed extension adding Native SDK markup highlighting plus diagnostics, hover, and completion through the SDK language server.

## Contributing

Built something with Native SDK? Read the [curation rules](rules.md) and [contribution guide](contributing.md) before opening a pull request, or [suggest a project](https://github.com/henryoman/awesome-vercel-native/issues/new?template=project-suggestion.yml) if you found something that should be reviewed.

<p align="center">
  <a href="https://x.com/ctatedev/status/2075016514860650685"><u>Join the conversation</u></a>
</p>
