<p align="center">
  <img src="assets/nativesdkawesomelist.png" alt="Vercel Native SDK Awesome List" width="100%">
</p>

<p align="center">
  <a href="https://awesome.re"><img src="https://awesome.re/badge.svg" alt="Awesome"></a>
</p>

> A community-curated collection of apps, examples, themes, and tools built with Native SDK, an open-source project from [Vercel Labs](https://github.com/vercel-labs).

[Native SDK](https://native-sdk.dev) is Vercel's open-source toolkit for building fast, lightweight native apps with declarative `.native` views, TypeScript cores compiled ahead of time (or Zig by choice), GPU surfaces, WebViews, automation, cross-platform packaging, and a schema-backed `app.json` manifest.

## Contents

- [Official](#official)
- [Libraries & Packages](#libraries--packages)
- [Framework Integrations](#framework-integrations)
- [Apps](#apps)
- [Examples](#examples)
- [Skills](#skills)
- [Tooling](#tooling)

## Official

- [App Model](https://native-sdk.dev/app-model) - Model, message, update, effect, and hot-reload architecture for Native SDK apps.
- [Changelog](https://github.com/vercel-labs/native/blob/main/CHANGELOG.md) - Version-by-version record of Native SDK features, component additions, fixes, and migration notes.
- [Config](https://native-sdk.dev/app-zon) - Schema-backed `app.json` manifest reference for metadata, permissions, capabilities, windows, packaging, security, and the supported `app.zon` compatibility format.
- [Native SDK](https://github.com/vercel-labs/native#readme) - Source repository for the Vercel Labs Native SDK.
- [Philosophy](https://native-sdk.dev/philosophy) - Design principles behind Native SDK's native rendering, explicit state model, simple authoring, customizable defaults, and agent-driven workflows.
- [Platform Support](https://native-sdk.dev/platform-support) - Current macOS, Linux, Windows, iOS, and Android host, rendering, input, WebView, packaging, and verification support matrix.
- [Quick Start](https://native-sdk.dev/quick-start) - Install the CLI, create an app, run it locally, and build it.
- [ScriptC](https://github.com/vercel-labs/scriptc#readme) - Vercel Labs compiler used by Native SDK to turn supported TypeScript cores and services into native code without shipping Node or a JavaScript engine.
- [Testing](https://native-sdk.dev/testing) - Headless app tests, deterministic fixtures, accessibility assertions, screenshots, automation, and record/replay workflows.
- [TypeScript Cores](https://native-sdk.dev/typescript) - TypeScript app-core subset, effects, subscriptions, and the Node-based development loop.
- [TypeScript Services](https://native-sdk.dev/typescript/services) - Static-tier TypeScript services for filesystem, parsing, and other work outside the deterministic app core.
- [Updates](https://native-sdk.dev/updates) - Native macOS update feeds, Ed25519 signing, atomic installation, rollback, and updater packaging.

## Libraries & Packages

- [`@native-sdk/core`](https://github.com/vercel-labs/native/tree/main/packages/core#readme) - Official TypeScript authoring package containing the app-core checker, compiler surface, and SDK modules for Native SDK applications.
- [Component Catalog](https://native-sdk.dev/components) - Official catalog of native-rendered component families with Native markup, TypeScript and Zig examples, builder equivalents, generated attribute references, and engine-rendered previews.
- [Media Surface](https://native-sdk.dev/components/media-surface) - Component for presenting externally produced RGBA textures such as video, camera, or custom-renderer frames through a model-bound surface ID.
- [Native SDK Packages](https://native-sdk.dev/packages) - NPM package and CLI distribution for the SDK, including platform-specific binaries and the bundled SDK source.
- [Tooltip](https://native-sdk.dev/components/tooltip) - Runtime-managed anchored tooltip with hover intent, keyboard-focus behavior, configurable delay, and deterministic automation support.
- [Weaver](https://github.com/SunkenInTime/weaver#readme) - Pre-alpha Windows and macOS desktop-widget platform with a TSX authoring SDK, CLI, Zig and QuickJS runtime, and a maintained Native SDK fork for transparent desktop surfaces.

## Framework Integrations

- [Android Example](https://github.com/vercel-labs/native/tree/main/examples/android#readme) - Android host using Kotlin, a `SurfaceView`, JNI, and the Native SDK C ABI for lifecycle, input, accessibility, and rendering.
- [Embedded App](https://native-sdk.dev/embed) - Embed Native SDK applications and rendering surfaces inside platform-owned mobile or desktop hosts through the C ABI.
- [Frontend Integration](https://native-sdk.dev/frontend) - Use existing web frontends in Native SDK apps.
- [iOS Example](https://github.com/vercel-labs/native/tree/main/examples/ios#readme) - UIKit and Swift host using a Native SDK static library and C ABI for lifecycle, viewport, input, accessibility, and rendering.
- [Next.js Example](https://github.com/vercel-labs/native/tree/main/examples/next#readme) - Native SDK shell around a Next.js frontend.
- [React Example](https://github.com/vercel-labs/native/tree/main/examples/react#readme) - Native SDK shell around a React frontend.
- [Svelte Example](https://github.com/vercel-labs/native/tree/main/examples/svelte#readme) - Native SDK shell around a Svelte frontend.
- [Vite Integration](https://github.com/vercel-labs/native/pull/98) - Native SDK shell for an existing Vite project, with frontend configuration, environment-based source selection, and development origin setup.
- [Vue Example](https://github.com/vercel-labs/native/tree/main/examples/vue#readme) - Native SDK shell around a Vue frontend.
- [WebViews](https://native-sdk.dev/webviews) - Embed and compose WebView surfaces alongside native UI.

## Apps

- [Agent-Farm](https://github.com/jasonkneen/Agent-Farm-Web-Desktop/tree/main/desktop#readme) - macOS AI-agent control plane with a Native SDK and Zig shell around a React workspace for local and remote agent silos, provider routes, and streamed sessions.
- [AI Souls](https://github.com/gkurt/ai-souls#readme) - Cross-platform coding-agent event overlays rendered with Native SDK native views and GPU surfaces, with a CLI and Claude Code hook installer.
- [Artemis](https://github.com/boydvoid/artemis#readme) - Early macOS and Linux database browser for PostgreSQL and SQLite using a Native SDK WebView shell, Zig-native database drivers, and a React data grid.
- [Audiobook Maker](https://github.com/lichen0114/audiobook-maker/tree/main/desktop#readme) - Native macOS audiobook generation app for a Kokoro TTS backend using Native SDK markup, Zig state, native file picking, and bundled Python, MLX, FFmpeg, and espeak runtime dependencies.
- [Bento](https://github.com/danielpang/bento/tree/main/apps/mac#readme) - Native macOS board for coordinating coding-agent pipelines, authored with a TypeScript core and Native markup and backed by the Bento CLI and API.
- [Chessboard](https://github.com/hxddh/chessboard#readme) - macOS and Windows chess app using a Native SDK WebView shell, canvas rendering, Stockfish, lessons, puzzles, game analysis, and PGN workflows.
- [Chutes E2EE Native SDK Proof](https://github.com/alex-drocks/chutes-e2ee-chat-nativesdk#readme) - Native-rendered proof app for encrypted Chutes.ai chat requests using Zig, Native markup, `fx.fetch`, and Native SDK automation.
- [CodeCaddie](https://github.com/tailored-ai-solutions/codecaddie#readme) - Local-first desktop product-evaluation app whose Native SDK 0.10.1 interface uses Zig and Native markup alongside a Rust analysis core, encrypted local state, and installed coding-agent CLIs.
- [CodeSurf](https://github.com/jasonkneen/codesurf/tree/main/desktop#readme) - macOS and Linux Native SDK WebView shell for a React coding workspace, with packaged Node sidecars, a loopback terminal gateway, native dialogs, and restricted bridge commands.
- [Compressor](https://github.com/sonnylazuardi/compressor#readme) - Native Windows image compressor using Native markup, Zig state, native file dialogs, drag and drop, and Bun-powered WebP encoding.
- [Faku](https://github.com/keejkrej/faku#readme) - macOS and Linux coding-agent desktop client using Native markup, a Zig core, native GPU rendering, and current `app.json` configuration for Vercel fx, Waku, and ACP-compatible providers.
- [GIFBin](https://github.com/henryoman/gifbin#readme) - Native GIF creation app using a Native SDK GPU surface, canvas widgets, Zig state, drag and drop, native dialogs, image decoding, and GIF export.
- [Goban](https://github.com/hxddh/goban#readme) - macOS and Windows Gomoku app using a Native SDK WebView shell and canvas rendering, with AI play, tactical exercises, analysis, and SGF import and export.
- [Hyper Term](https://github.com/phodal/hyper-term#readme) - macOS-first terminal and coding-agent workspace using Native SDK for native chrome, a Rust-owned PTY bridge, and an anchored system WebView for terminal rendering.
- [Inbox Zero Mail](https://github.com/inbox-zero/inbox-zero-mail/tree/main/NativeApp#readme) - Cross-platform Gmail and Outlook client rendered with Native SDK and Zig, with OAuth, native multi-window composition, search, message actions, and deterministic tests.
- [Lavalamp](https://github.com/root-daemon/lavalamp-rewritten#readme) - Local AI coding assistant with a Native SDK desktop client for sessions, streamed conversations, tool results, permissions, questions, and composer workflows.
- [Lumiveo](https://github.com/fujahgabriel/Lumiveo#readme) - macOS app-demo video editor using a Native SDK Zig and WebView shell, React and Remotion editing, native dialogs, and a bundled local worker.
- [Maat](https://github.com/lzitser23/maat#readme) - Local-first macOS and Windows visual asset manager using Native SDK, Zig, React, SQLite, native file operations, and a system WebView.
- [Mac Cleaner](https://github.com/jellydn/mac-cleaner#readme) - Native macOS cleaner dashboard using Native SDK markup and Zig to run Mole status, cleanup, optimization, purge, and history commands.
- [MDitor](https://github.com/mejiasd3v/mditor#readme) - Native macOS Markdown editor and viewer using Native SDK and Zig for a GPU-rendered split editor and preview with GFM, LaTeX math, Mermaid diagrams, and file associations.
- [mdv](https://github.com/Sunseeker/md-viewer#readme) - Minimal macOS Markdown viewer using a Native SDK and Zig shell with a system WebView, live reload, syntax highlighting, Mermaid diagrams, and Finder file associations.
- [Mousemove](https://github.com/wjx/mousemove#readme) - Native Windows mouse activity utility using Native SDK canvas rendering, raw input handling, background timers, and a click-through desktop overlay.
- [Native Desktop](https://github.com/quochuydev/native-desktop#readme) - Small native macOS app using Native SDK markup and TypeScript with automated releases and an in-app update check.
- [Notary](https://github.com/zig-nostr/notary#readme) - Early macOS Nostr remote signer whose Native SDK approval UI stays separate from the daemon holding the encrypted key.
- [OCPP DebugKit Studio](https://github.com/ocpp-debugkit/studio#readme) - Early-stage native OCPP charging-session debugger built with Zig and Native SDK, with macOS/Linux CI and automation-driven smoke testing.
- [OfficeMachine Music](https://github.com/brianrabil/officemachine/tree/main/apps/music-player#readme) - Local-first macOS music player rendered entirely with Native SDK, with album browsing, search, native menus, cover art, playback controls, and a persistent queue.
- [OfficeMachine Video](https://github.com/brianrabil/officemachine/tree/main/apps/video-editor#readme) - Local-first video editor using Native SDK, React, Remotion, native project files, local media storage, and an optional AI editing agent.
- [openbar2000](https://github.com/atresnjo/openbar2000#readme) - Native macOS audio player using Native SDK markup and TypeScript core logic with local-file playback, Spotify integration, keyboard controls, and a bundled Rust helper.
- [Petdex Desktop](https://github.com/crafter-station/petdex/tree/main/packages/petdex-desktop-native#readme) - Native desktop-pet renderer using Native SDK, atlas-backed animation, model-driven pet states, and automation-based screenshot testing without a WebView or sidecar.
- [Phux Cockpit](https://github.com/no-phux/phux-cockpit#readme) - Native macOS terminal workspace using a maintained Native SDK fork, libghostty-vt, PTYs, persistent tabs and split-pane trees, accessibility semantics, GPU rendering, and an isolated WebView surface.
- [Plaza](https://github.com/zig-nostr/plaza#readme) - Fast, local-first Nostr client built with Zig and Native SDK, with native-rendered feeds, profiles, relays, search, and cross-platform CI.
- [Press](https://github.com/Lulzx/press#readme) - Native macOS video compressor using Native SDK, Zig, drag and drop, file dialogs, live FFmpeg progress, and quality presets.
- [Project Orbit](https://github.com/Tarachand-Gupta/project-orbit#readme) - AI sandbox game shipping a macOS and Linux desktop shell built with Native SDK, a system WebView, and a Zig bridge.
- [Qrcode](https://github.com/doubleyeh/qrcode#readme) - Native Windows QR-code generator using a Native SDK and Zig shell with a WebView2-rendered interface.
- [RealTimeTrains](https://github.com/charlie-niekirk/rtt-desktop#readme) - Native macOS client for UK live train times using a TypeScript core, Native markup, local pins, station search, and service detail views.
- [RefRain](https://github.com/2youg1/RefRain#readme) - Cross-platform local manuscript workbench whose Native SDK surface combines a compiled TypeScript core, Native markup, and Zig rendering with a Rust document and agent-workflow backend.
- [Relay](https://github.com/arnaudmanaranche/relay/tree/main/relay-menubar#readme) - Read-only macOS menu-bar companion using a TypeScript core, Native markup, and the current `app.json` schema to surface Relay pipeline runs needing attention.
- [Shriflow](https://github.com/shrix1/shriflow#readme) - Native macOS push-to-talk dictation app using Native SDK markup and Zig with local or cloud transcription, LLM cleanup, global text injection, and a recording HUD.
- [Signet](https://github.com/zig-nostr/signet#readme) - Native macOS Nostr signer using a Native SDK and Zig approval interface for NIP-46 requests handled by an isolated daemon.
- [SkillManager](https://github.com/TudorAndrei/SkillManager#readme) - macOS and Linux agent-skill manager using Native SDK, Zig bridge commands, and a React WebView to discover, install, update, and remove skills.
- [SUB/WAVE Desktop](https://github.com/getsubwave/subwave-desktop#readme) - Cross-platform Native SDK internet-radio player with stream playback, station data, spectrum visualization, tray controls, and a mini-player window.
- [Timex](https://github.com/nealpro/timex#readme) - Native project timer and scheduler using a Native SDK interface, Zig, SQLite, macOS notifications, and a companion MCP server for coding-agent control.
- [Token Tach](https://github.com/phall1/token-tach#readme) - Native macOS menu bar app for AI coding-agent token usage using Native SDK, Zig, Metal rendering, local ledger tailing, and a vendored Native SDK fork for popover and status-item support.
- [Video Transcribe](https://github.com/stevederico/video-transcribe-mac#readme) - Native macOS transcription app using Native SDK markup and a TypeScript core with local whisper.cpp and optional xAI speech-to-text backends.
- [Widgoal](https://github.com/eyadhammouda/widgoal#readme) - Native macOS football score widget using Native SDK native views, a Metal GPU surface, ESPN score data, league and team following, and live menu bar updates.
- [xvibe](https://github.com/ErzenXz/xvibe#readme) - Cross-platform native command center for Codex, Claude, and OpenCode using Native SDK markup, Zig process effects, streaming output, cancellation, and diff verification.

## Examples

- [AgentCord Native Prototype](https://github.com/preschian/agentcord/tree/main/native#readme) - Windows-first Native SDK prototype for Discord Rich Presence, coding-agent session detection, usage reporting, and a tray-driven status interface.
- [Browser](https://github.com/vercel-labs/native/tree/main/examples/browser#readme) - Layered-WebView browser example with isolated page content, app-owned navigation controls, explicit security policy, and system or Chromium engine support.
- [Build Cleaner Native](https://github.com/jasonkneen/build-cleaner/tree/main/examples/native-cleaner#readme) - Native SDK system-WebView wrapper around a Rust disk-scanning CLI, demonstrating loopback-only integration, live progress, and guarded deletion.
- [Calculator](https://github.com/vercel-labs/native/tree/main/examples/calculator#readme) - Small native UI app with markup, keyboard input, chrome shortcuts, and theming.
- [Capabilities](https://github.com/vercel-labs/native/tree/main/examples/capabilities#readme) - Guarded native services for notifications, clipboard, credentials, dialogs, file drops, URL schemes, file associations, and platform support discovery.
- [Canvas Preview](https://github.com/vercel-labs/native/tree/main/examples/canvas-preview#readme) - Mixed native canvas and WebView panes in one window.
- [Channel Monitor](https://github.com/vercel-labs/native/tree/main/examples/channel-monitor#readme) - Native-rendered monitor demonstrating external-source channels, worker-thread delivery, back-pressure, and replay-safe shutdown.
- [Chatbot](https://github.com/vercel-labs/native/tree/main/examples/chatbot#readme) - TypeScript and Native markup chat client demonstrating streaming Vercel AI Gateway requests, text editing, environment messages, and deterministic replay.
- [Code Editor](https://github.com/vercel-labs/native/tree/main/examples/code-editor#readme) - Native code editor demonstrating a platform folder picker, bounded filesystem tree, independent windows, and syntax-highlighted source editing.
- [Command App](https://github.com/vercel-labs/native/tree/main/examples/command-app#readme) - One command routed consistently through a native toolbar, app menu, tray menu, keyboard shortcut, and trusted WebView bridge.
- [Deck](https://github.com/vercel-labs/native/tree/main/examples/deck#readme) - Custom-skinned two-window audio deck demonstrating model-declared windows, native playback, registered fonts and icons, deterministic animation, and custom chrome.
- [Effects Probe](https://github.com/vercel-labs/native/tree/main/examples/effects-probe#readme) - Focused exercise of spawn, fetch, filesystem, cancellation, worker-wake, and result-delivery effects.
- [Feed](https://github.com/vercel-labs/native/tree/main/examples/feed#readme) - Native-rendered 100,000-row feed demonstrating windowed list virtualization and runtime-owned scrolling.
- [GPU Components](https://github.com/vercel-labs/native/tree/main/examples/gpu-components#readme) - Interactive Native UI specimens demonstrating component composition, disclosure trees, anchored menus, and controlled state.
- [GPU Dashboard](https://github.com/vercel-labs/native/tree/main/examples/gpu-dashboard#readme) - Dense native dashboard UI with GPU-rendered widgets.
- [GPU Surface](https://github.com/vercel-labs/native/tree/main/examples/gpu-surface#readme) - Metal-backed GPU surface composed beside native controls and WebView content.
- [Habits](https://github.com/vercel-labs/native/tree/main/examples/habits#readme) - Smallest first-party Native markup app, with a plain model, typed messages, and update loop.
- [Hello Native](https://github.com/qiuzhanghua/hello-native#readme) - Focused native-rendered counter example using Native SDK markup, a Zig model and update loop, GPU surfaces, hot reload, and UI tests.
- [Kanban](https://github.com/vercel-labs/native/tree/main/examples/kanban#readme) - Builder-view board demonstrating native drag interactions and model-driven columns and cards.
- [Markdown Viewer](https://github.com/vercel-labs/native/tree/main/examples/markdown-viewer#readme) - Native editor and preview demonstrating file effects, recent-file persistence, controlled scrolling, system appearance, and markup rendering.
- [Menu Bar](https://github.com/vercel-labs/native/tree/main/examples/menu-bar#readme) - TypeScript and Native markup example for accessory startup, model-driven status items, hide-to-tray lifecycle, commands, and persisted state.
- [Mobile Canvas](https://github.com/vercel-labs/native/tree/main/examples/mobile-canvas) - Static-library canvas app consumed by the Native SDK iOS and Android embedding hosts.
- [Mobile Shell](https://github.com/vercel-labs/native/tree/main/examples/mobile-shell#readme) - Shared mobile-shell metadata for native UIKit and Android headers, commands, WebView workspaces, keyboard handling, and lifecycle forwarding.
- [Native Panels](https://github.com/vercel-labs/native/tree/main/examples/native-panels#readme) - Native split panels and stacked controls composed around WebView content.
- [Native Shell](https://github.com/vercel-labs/native/tree/main/examples/native-shell#readme) - Native toolbar, sidebar, title accessory, and status bar around a WebView workspace with shared commands and child-window control.
- [Notes](https://github.com/vercel-labs/native/tree/main/examples/notes#readme) - Persistence example with effects, restore on boot, dialogs, and search.
- [Official Examples](https://github.com/vercel-labs/native/tree/main/examples#readme) - Native SDK examples covering native UI, WebViews, framework shells, GPU surfaces, mobile embedding, and platform capabilities.
- [PULSE](https://github.com/dirnbauer/webconsulting-typo3-lab/tree/main/apps/news-native-studio#readme) - Native-rendered TYPO3 editorial-cockpit prototype using Zig and Native markup to demonstrate newsroom workflows, context menus, command navigation, and deterministic UI tests without a WebView.
- [Record Store](https://github.com/vercel-labs/native/tree/main/examples/record-store#readme) - TypeScript and Native markup example demonstrating capability-gated records, prefix reads, atomic seeding, updates, and deletes.
- [Relational Notes](https://github.com/vercel-labs/native/tree/main/examples/relational-notes#readme) - SQLite example demonstrating append-only migrations, checked SQL, generated typed queries, atomic writes, FTS5, and live queries.
- [Service Feed Reader](https://github.com/vercel-labs/native/tree/main/examples/service-feed-reader#readme) - TypeScript example demonstrating `Cmd.fetch`, a generated `@native-sdk/services` parser client, typed records, and replay without the network or service process.
- [Soundboard](https://github.com/vercel-labs/native/tree/main/examples/soundboard#readme) - Native media-style interface with cover art, context menus, timers, and custom theming.
- [Soundboard TypeScript](https://github.com/vercel-labs/native/tree/main/examples/soundboard-ts#readme) - Multi-module TypeScript and Native markup music player demonstrating audio effects, subscriptions, search, assets, context menus, and adaptive layout.
- [Split Collapse](https://github.com/vercel-labs/native/tree/main/examples/split-collapse#readme) - Official native-rendered example comparing runtime, markup-declared, and manual pane-collapse animation while measuring frame pacing and optional WebView reflow.
- [System Monitor](https://github.com/vercel-labs/native/tree/main/examples/system-monitor#readme) - Zig-core process monitor demonstrating timers, subprocess effects, native charts and tables, model-declared settings, and confirmation flows.
- [System Monitor TypeScript](https://github.com/vercel-labs/native/tree/main/examples/system-monitor-ts#readme) - TypeScript and Native markup system monitor demonstrating process effects, timers, byte parsing, tables, charts, controlled scrolling, and confirmation flows.
- [Terminal](https://github.com/vercel-labs/native/tree/main/examples/terminal#readme) - Recordable native terminal using PTY effects, libghostty-vt, canvas-rendered text, selection, scrollback, and byte-identical offline replay.
- [UI Inbox](https://github.com/vercel-labs/native/tree/main/examples/ui-inbox#readme) - Native-rendered task inbox demonstrating the declarative canvas builder, structural widget identity, flex layout, and typed input messages.
- [Video Player](https://github.com/vercel-labs/native/tree/main/examples/video-player#readme) - Native media example demonstrating declarative video playback, custom transport controls, media-surface textures, and replayable transport events.
- [Voice Memo](https://github.com/vercel-labs/native/tree/main/examples/voice-memo#readme) - TypeScript-core recorder demonstrating microphone or system-audio capture, live input levels, PCM WAV export, and playback on macOS and Windows.
- [WebView](https://github.com/vercel-labs/native/tree/main/examples/webview#readme) - Inline-HTML shell demonstrating bridge commands, window management, automation, and system or Chromium WebView engines.
- [Workbench](https://github.com/vercel-labs/native/tree/main/examples/workbench#readme) - Resizable terminal-and-browser workspace demonstrating the runtime terminal component, PTY effects, WebView anchoring, and recorded-session replay.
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

- [Harness GUI](https://github.com/Morphicai/harness-gui#readme) - Human-interaction SDK and MCP server with a packaged Native SDK shell for notifications, approvals, structured forms, tray behavior, and secrets that stay outside model context.
- [Native SDK CLI](https://native-sdk.dev/cli) - Commands for initializing, developing, checking, testing, building, packaging, and automating apps.
- [Native Markup Extension](https://github.com/vercel-labs/native/tree/main/editors/native-markup#readme) - Editor support for `.native` markup.
- [Themes](https://github.com/henryoman/awesome-vercel-native/tree/main/themes#readme) - Browse Native SDK themes, open the visual gallery, install packs, and read the theme-pack specification.
- [Tree-sitter Native](https://github.com/alvgaona/tree-sitter-native#readme) - MIT-licensed Tree-sitter grammar for Native SDK `.native` markup, with fixtures tracked against the SDK validator.
- [Zed Native SDK](https://github.com/alvgaona/zed-native-sdk#readme) - MIT-licensed Zed extension adding Native SDK markup highlighting plus diagnostics, hover, and completion through the SDK language server.

## Contributing

Built something with Native SDK? Read the [curation rules](rules.md) and [contribution guide](contributing.md) before opening a pull request, or [suggest a project](https://github.com/henryoman/awesome-vercel-native/issues/new?template=project-suggestion.yml) if you found something that should be reviewed.

<p align="center">
  <a href="https://x.com/ctatedev/status/2075016514860650685"><u>Join the conversation</u></a>
</p>
