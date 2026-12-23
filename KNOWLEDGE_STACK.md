# KNOWLEDGE_STACK.md
> My personal tech stack registry for Claude and Claude Code sessions.
> **Rule:** If a technology is in "Known & Comfortable", use it freely. If it's unlisted or unfamiliar, explain it before using it — what it is, why it fits, and key tradeoffs — then ask before proceeding. If approved, add it to "Learning / Recently Added" with a date and context note.
>
> **Agents:** read [AGENTS.md](AGENTS.md) for the full operating contract + prompting principles, [PATTERNS.md](PATTERNS.md) for how to build the patterns below, and [README](README.md) for orientation.

---

## 📋 How to Use This File (for Claude / Claude Code)

1. **Before introducing any library, framework, pattern, or service**, check this file.
2. If it's in **Known & Comfortable** → proceed without explanation.
3. If it's in **Learning / Recently Added** → briefly acknowledge it's new to me and proceed with light guidance.
4. If it's **not listed** → pause, explain it, justify it, and ask for approval before writing code that depends on it.
5. After approval → **append it to the Learning section** with today's date, the project context, and a one-line rationale.

---

## ✅ Known & Comfortable

### Languages
- **C# / .NET** — OOP, async/await, LINQ, API design, GC behavior, error handling, generics
- **TypeScript / JavaScript** — typing patterns, async patterns, ES modules, DOM
- **Python** — scripting, basic OOP; note: not deeply proficient in advanced Python patterns
- **Dart / Flutter** — widget tree, state management, cross-platform mobile, platform channels
- **SQL** — raw queries, joins, migrations, indexes
- **Swift** — native iOS/watchOS development (SwiftUI, WatchKit, Combine, Observation); YogaFlow watch app

### Frontend
- **React** — functional components, hooks (useState, useEffect, useContext), component composition
- **Next.js (App Router)** — file-based routing, server/client components, layout patterns
- **HTML / CSS** — semantic markup, flexbox, grid, responsive design
- **Tailwind CSS** — utility-first styling, responsive modifiers
- **Three.js** — 3D scene setup, meshes, cameras, lighting, basic geometry
- **GSAP** — timeline animations, scroll triggers, easing
- **Howler.js** — web audio, sound management
- **Shadcn** - A set of beautifully designed components that you can customize, extend, and build on. The foundation of beautiful design system components
- **React Bits** - UI Component Framework for building beautiful custom components, built on top of shadcn
- **Aceternity UI** - UI Component Framework for building beautiful custom components, , built on top of shadcn
- **Magic UI** - UI Component Framework for building beautfiul custom components, built on top of shadcn
- **Framer Motion** (`motion`) — declarative React animation; calm, reduced-motion-aware micro-interactions
- **Headless UI** — unstyled, accessible React component primitives
- **Radix UI** — headless UI primitives (the base shadcn builds on)
- **Lucide / Heroicons / Font Awesome** — React/web icon sets
- **next-themes** — light/dark theme management for Next.js
- **next-intl** — i18n + locale routing for Next.js (en/de/es/fr/tr)
- **react-hook-form** (+ `@hookform/resolvers`) — form state & validation, paired with Zod
- **Flowbite / flowbite-react** — Tailwind component library
- **Recharts / ApexCharts** — React charting libraries
- **fl_chart** — Flutter charting (mood, stats, coverage)
- **clsx / tailwind-merge / class-variance-authority** — Tailwind class composition utilities
- **PWA** — installable, phone-first web apps (service workers, Web Push); Lobbi & Chorus

### Backend
- **FastAPI** — routing, dependency injection, Pydantic models, async endpoints
- **Node.js / Express** — REST APIs, middleware, routing
- **NestJS** — modules, controllers, services, dependency injection
- **.NET / ASP.NET** — controllers, middleware, DI container, minimal APIs
- **Firebase Cloud Functions** — serverless host for the NestJS APIs (Node 18–24)
- **NestJS modules** — `@nestjs/config`, `@nestjs/throttler` (rate limiting), `@nestjs/swagger` (OpenAPI), `@nestjs/schedule` (cron)
- **class-validator / class-transformer** — NestJS DTO validation & serialization
- **Zod** — schema validation + env parsing, shared across client & server (default validation layer)
- **Helmet** — HTTP security headers
- **Handlebars** — server-side templating (transactional emails)
- **Multer / Busboy** — multipart file-upload handling
- **PowerSync** — offline-first sync engine (local SQLite ↔ Supabase Postgres), self-hosted on Fly.io

### Mobile
- **.NET MAUI Blazor Hybrid** — component lifecycle, platform services, WebView bridge, Android/Windows targeting
- **Flutter** — widgets, Navigator, platform channels, state (Provider/Riverpod basics)
- **Material 3** — Flutter Material Design foundation
- **go_router** — declarative routing/navigation for Flutter
- **flutter_secure_storage** — encrypted Keychain/Keystore storage for keys & tokens
- **shared_preferences** — lightweight key-value local storage
- **flutter_local_notifications** (+ `timezone`) — scheduled local notifications
- **workmanager** — background task scheduling
- **just_audio / audioplayers / record** — audio playback & recording
- **video_player** — video playback
- **image_picker / file_picker / share_plus** — media & file pickers / sharing
- **cached_network_image** — network image loading with caching
- **google_fonts** — runtime Google Fonts in Flutter
- **permission_handler** — runtime permission requests
- **connectivity_plus / device_info_plus / sensors_plus / package_info_plus** — device & runtime info, sensors
- **flutter_blue_plus** — Bluetooth LE
- **flutter_dotenv** — env loading in Flutter

### GIS / Mapping
- **ArcGIS Runtime SDK** — offline map downloads, OAuth authentication, basemap sessions, pin/geofence management, native MapView + Blazor WebView hybrid architecture
- **Mapbox** (`mapbox_maps_flutter`) — map rendering, custom styles & geocoding
- **Google Maps / Places API** — place data, address autocomplete, venue enrichment
- **geolocator / geocoding / location** — device GPS & address↔coordinate conversion

### Databases & Storage
- **SQLite** — embedded DB, schema design, pragmas
- **Dapper** — micro-ORM, raw SQL mapping, typed queries
- **Firebase (Realtime Database)** — real-time sync, rules, client SDK
- **Firebase Hosting** — static/SPA deployment, custom domains
- **PostgreSQL** — relational DB via Supabase (RLS, raw-SQL migrations)
- **Drift** — type-safe Dart SQLite ORM; local-first source of truth (codegen via build_runner)
- **sqflite** — direct Flutter SQLite access
- **Cloud Firestore** — Firebase document database
- **Firebase Cloud Storage** — file/asset/blob storage
- **Redis** (Upstash, `ioredis`) — ephemeral / TTL key store
- **IndexedDB** — in-browser store for the hover-define extension (context/RAG)

### AI / LLM
- **Anthropic Claude API** — Messages API, system prompts, multi-turn conversations, tool use / function calling
- **Claude Code** — agentic CLI coding, CLAUDE.md patterns, subagent pipelines, FEATURES.md tracking
- **Prompt Engineering** — chain-of-thought, role prompting, structured output, XML tags, verification layers
- **CrewAI** — multi-agent orchestration (certified); role/task/crew patterns
- **yt-dlp** — YouTube/Instagram media download, transcript extraction, format handling
- **Hugging Face** — model/dataset/Space hub; MCP connector exposes Hub search plus callable Gradio Spaces as tools (https://huggingface.co)
- **FLUX.1-Krea-dev** — photorealistic text-to-image model; seeded, reproducible generation for the meal-prep recipe card photos (https://huggingface.co/spaces/mcp-tools/FLUX.1-Krea-dev)
- **OpenAI API** — GPT-4o + embeddings (Node & Dart SDKs)
- **Voyage AI** — semantic embeddings (`voyage-3.5`)
- **flutter_gemma** — on-device LLM inference (Gemma/Qwen) for private summarization
- **RunwayML** — text/image → video generation
- **Promptfoo** — LLM eval framework (tone/values + structured-output, Claude-graded)

### DevOps & Infrastructure
- **Git / GitHub** — branching, PRs, Actions basics, submodules
- **Docker** — Dockerfiles, containers, basic compose
- **Firebase Hosting** — deploy pipeline, rewrites, caching
- **GitHub Actions** — CI/CD (lint, type-check, test, deploy) across web/api/mobile
- **Fly.io** — container hosting for NestJS APIs & sync services (Docker + fly.toml)
- **Vercel** — Next.js frontend hosting (Lobbi, Chorus)
- **Firebase CLI / Emulator Suite** — serverless deploy & local emulation
- **Supabase CLI** — linked-project config & versioned SQL migrations
- **Google Cloud Scheduler** — scheduled/cron HTTP jobs (ingestion, sync)
- **GitHub Packages** — private npm registry for `@camerongamble36/*` packages
- **RabbitMQ / AMQP** (`amqplib`) — message broker (canvas messaging-api)
- **Multi-environment pipelines** — dev / beta / production (Firebase & Supabase projects)

### Auth & APIs
- **OAuth 2.0** — authorization code flow, token refresh, PKCE
- **REST** — resource design, status codes, versioning conventions
- **Google Drive API** — file read/write, permissions, MCP integration
- **Supabase Auth** (+ `@supabase/ssr`) — email magic-link / OTP sign-in, JWT, RLS-based access
- **Firebase Authentication** (+ `firebase-admin`) — user/admin auth & server-side token verification
- **HMAC-signed stateless tokens** — hand-rolled signed access tokens via `node:crypto` (anonymous participant/teacher links)
- **google_sign_in** — Google OAuth on mobile
- **local_auth** — biometric / PIN unlock
- **mTLS** — mutual-TLS one-time job-key protocol for service-to-service auth
- **Internal API-key guards** — shared-secret service-to-service auth (`x-api-key` / `x-internal-key`)

### Testing
- **Jest** (+ `ts-jest`) — primary unit/e2e runner for Node, NestJS & Next.js
- **Supertest** — HTTP endpoint assertions (NestJS e2e)
- **Vitest** — fast unit tests (design-system React packages)
- **@testing-library/react** (+ `jest-dom`, `user-event`) — React component testing
- **Mocha / Chai / Sinon** — web unit & contract testing
- **flutter_test / integration_test** — Flutter unit, widget & integration tests
- **firebase-functions-test** — Firebase Functions test harness
- **XCTest / Swift Testing** — native watchOS unit & UI tests
- *(Playwright — already logged under Learning / Recently Added)*

### State Management
- **Riverpod** (`flutter_riverpod`, `riverpod_annotation`) — primary Flutter state & DI
- **Provider** — Flutter state / DI (canvas, michelin, yogicam)
- **get_it** — service locator / dependency injection (Flutter)
- *(React: hooks + Server Components; forms via react-hook-form — no external store)*

### Build & Tooling
- **build_runner** — Dart code-generation driver
- **drift_dev** — Drift database codegen
- **freezed / json_serializable** — Dart immutable models & JSON codegen
- **ESLint** — JS/TS linting (`eslint-config-next`, `typescript-eslint`)
- **Prettier** (+ `prettier-plugin-tailwindcss`) — formatting & Tailwind class ordering
- **flutter_lints** — Dart/Flutter lint ruleset
- **PostCSS / Autoprefixer** — CSS processing for Tailwind
- **npm workspaces** — monorepo management (Lobbi)
- **sharp / plaiceholder** — build-time image optimization & blur placeholders
- **flutter_launcher_icons / flutter_native_splash** — app icon & splash generation
- **Xcode** — native watchOS build system
- *(Style Dictionary & culori — already logged under Learning / Recently Added)*

### Security & Crypto
- **AES-256-GCM / PBKDF2 / HKDF** — on-device E2EE & key derivation via `encrypt` + `pointycastle` (Dart) and `node:crypto` (server) — Chapters' encrypted journal
- **flutter_secure_storage** — OS-keystore-backed secret storage (also listed under Mobile)

### Third-Party Services & Platforms
- **Supabase** — Postgres + Auth + Storage + Edge Functions (BaaS); the "house" backend for newer apps
- **Firebase / Google Cloud** — Auth, RTDB, Firestore, Storage, Functions, Hosting, Messaging, Scheduler
- **Stripe** — payments / checkout sessions & webhooks
- **Resend** — transactional & newsletter email
- **Mixpanel** — product analytics / event tracking
- **Spotify Web API** — playlists, song requests, play history
- **Twilio** — SMS messaging (raw REST)
- **MindBody API** — yoga class scheduling & booking sync
- **Trello API** — task automation
- **Upstash** — managed Redis (ephemeral keys)
- **Firebase Cloud Messaging (FCM)** — push notifications

---

## 🧩 Design Patterns

> Recurring "house" architectures I reach for, derived from my projects. The same rule applies: **prefer these for anything architectural**; propose a new pattern only with justification. **Build guides for each →** [PATTERNS.md](PATTERNS.md).

### Backend / API
- **BFF and Domain-API split** — Next.js App Router BFF ↔ separate NestJS domain API that owns DB + secrets _(lobbi, chorus)_ · [build](PATTERNS.md#1-bff-and-domain-api-split)
- **Layered NestJS service** — controllers → services → repositories, DTO validation at the edge _(lobbi, michelin, yogicam, canvas)_ · [build](PATTERNS.md#2-layered-nestjs-service)
- **Repository over raw-SQL migrations** — versioned hand-written SQL on Supabase Postgres, no ORM _(lobbi, community)_ · [build](PATTERNS.md#3-repository-over-raw-sql-migrations)
- **Firebase-Functions-hosted NestJS** — wrap a Nest app in `onRequest`, multi-env dev/beta/prod _(canvas, michelin, yogicam, form-api)_ · [build](PATTERNS.md#4-firebase-functions-hosted-nestjs)
- **Versioned ingestion pipeline** — adapter → parse → normalize → enrich → reconcile → canonical repo _(michelin)_ · [build](PATTERNS.md#5-versioned-ingestion-pipeline)

### Auth / Security
- **HMAC-signed stateless tokens** — `node:crypto` signed payloads for anonymous/link access, constant-time compare _(lobbi, community, chorus)_ · [build](PATTERNS.md#6-hmac-signed-stateless-tokens)
- **Internal API-key guard** — shared-secret service-to-service (Next ↔ Nest) _(lobbi, canvas, michelin, yogicam)_ · [build](PATTERNS.md#7-internal-api-key-guard)
- **On-device end-to-end encryption** — via the shared **e2ee-kit**: per-epoch data key locked per device (P-256), QR / guarded-PIN / recovery-code new-device paths, key change on a lost device, AAD-bound sealed fields; server stores only ciphertext _(chapters, e2ee-kit)_ · [build](PATTERNS.md#8-on-device-end-to-end-encryption)

### Mobile / Data
- **Flutter clean-layered with Riverpod** — Drift → repository/service → providers → UI, codegen via build_runner _(genesis, chapters, everyday)_ · [build](PATTERNS.md#9-flutter-clean-layered-with-riverpod)
- **Offline-first local-SQLite source of truth** — Drift at-rest truth synced to Supabase via PowerSync _(everyday, chapters)_ · [build](PATTERNS.md#10-offline-first-local-sqlite-source-of-truth)

### Cross-cutting
- **Cross-platform design tokens** — DTCG JSON → Style Dictionary (+culori) → CSS/Tailwind/Dart from one source _(canvas, genesis, chapters)_ · [build](PATTERNS.md#11-cross-platform-design-tokens)
- **Monorepo with shared schema package** — one Zod schema/types package shared across web + api _(lobbi, community; parallel Dart/TS in yogaflow)_ · [build](PATTERNS.md#12-monorepo-with-shared-schema-package)
- **Forced tool-use for structured LLM output** — Claude Messages API forced-tool schema for typed JSON, prompts reused in Promptfoo evals _(lobbi, yogicam)_ · [build](PATTERNS.md#13-forced-tool-use-for-structured-llm-output)

---

## 📚 Learning / Recently Added

| Date | Technology | Project | What it is | Why chosen | Tradeoffs |
|------|-----------|---------|------------|------------|-----------|
| 2025-06 | **yt-dlp** | PantryOS | CLI/Python lib for downloading YouTube/Instagram media including metadata and transcripts | Best-in-class for media ingestion; handles auth, formats, subtitles | No official API; CLI-wrapper pattern can be fragile to version changes |
| 2025-06 | **WhisperKit** | Cues | On-device speech recognition for Apple Silicon using OpenAI Whisper models | Privacy-first, low-latency; enables interruption detection without server round-trip | Apple/iOS only; model size vs. accuracy tradeoff |
| 2026-06 | **Playwright** (`@playwright/test`) | Canvas (web) | Cross-browser end-to-end testing framework that drives real browsers | De-facto standard for modern web e2e; auto-wait, parallelism, trace viewer; same suite runs against deployed beta via `E2E_BASE_URL` | Heavier/slower than unit tests; browser binaries to install & manage |
| 2026-06 | **Style Dictionary** (v4) | Canvas (design-system) | Build tool that compiles design tokens (DTCG JSON) to multiple platform outputs | One token source → CSS vars + Tailwind preset + Flutter Dart; makes cross-platform drift structurally impossible | Custom-format learning curve; adds a build step before web/mobile consume tokens |
| 2026-06 | **url_launcher** (`^6.3.2`) | Genesis | Official Flutter team plugin to open URLs (browser/email/tel) on the host platform | Canonical, first-party, low-risk way to open the era charters' external Google-Doc links from the Documents screen | Some schemes need iOS `Info.plist` / Android `<queries>` entries; plain `https` opens work out of the box |
| 2026-06 | **flutter_markdown_plus** (`^1.0.7`) | Genesis | Community-maintained drop-in for the discontinued official `flutter_markdown`; renders Markdown to Flutter widgets (`MarkdownBody`, `onTapLink`) | Lets user-authored doc notes/revisions render as formatted Markdown; near-identical API to the well-documented original, with `onTapLink` wired to url_launcher | Official package is discontinued, so the successor ecosystem is fragmented; another render dep for currently-light P0 content |
| 2026-06 | **culori** | Canvas (design-system) | JS color library with OKLCH / perceptual color math + gamut mapping | Generate perceptually-even token ramps with brand anchors pinned; reliable OKLCH↔sRGB conversion | Large general-purpose lib for a narrow use; build-time dependency in the token generator |
| 2026-06-26 | **image_picker** (`^1.1.2`) + **firebase_storage** (`^13.4.2`) | yogicam (mobile admin) | First-party camera/gallery picker + Firebase Cloud Storage SDK | Wire resource image upload in the admin app: pick a photo → upload to `resources/<folder>/` → store the download URL (`ImageUploadField`); both already "Known & Comfortable", logged here for provenance | `firebase_storage` major must track the pinned `firebase_core 4.x` (12.x conflicts → 13.x); Storage rules must allow admin writes under `resources/**` or uploads 403 |
| 2026-07-01 | **Google Cloud Run** | michelin-map (menu-worker) | Serverless container platform on GCP (scale-to-zero, pay-per-use) — the same runtime that gen-2 Firebase Functions already use | Host the Playwright menu-fetch worker in the **same GCP project as Firebase**: cheaper than a 2nd platform (free tier covers the low volume), runtime service-account via ADC (no key file to ship), one bill/IAM/logs. Chosen over Fly.io (2nd provider) and over cramming Chromium into a Function (fragile) | Cold start on first request after scale-to-zero; a Dockerfile/container to maintain vs a plain Function; browser workloads want ≥1 GiB memory |
| 2026-07-01 | **google-github-actions/auth** (`@v2`) | yogicam (CI) | Official GitHub Action that authenticates a workflow to Google Cloud — writes the SA key (or WIF creds) and exports `GOOGLE_APPLICATION_CREDENTIALS` as ADC | Replaced a hand-rolled "write SA key + set `GOOGLE_APPLICATION_CREDENTIALS`" step that intermittently left `firebase deploy` throwing "Failed to authenticate"; the action provides ADC that firebase-tools reliably consumes (fixed dev + prod deploys) | Still key-file based (not workload identity), so a revoked/disabled per-env SA key still fails — the action writes it but firebase can't get a token (this is exactly what broke beta) |
| 2026-07-01 | **flutter_svg** (`^2.x`) | everyday | Flutter package that renders (and `ColorFilter`-tints) SVG assets | Adopt the canvas design-system's Heroicon SVG icons the way the `chapters` app does — crisp, scalable, tintable — for the UI/UX overhaul; Material glyphs alone read generic | Slightly higher render cost than an icon font; SVG files must be bundled as assets |
| 2026-07-05 | **MCP server (Model Context Protocol)** | yogicam (admin API) | Anthropic's open protocol for exposing tools/data to Claude apps; a thin server adapter over an existing API so Claude Code / claude.ai can call it as tools | Turn the already-guarded NestJS admin API into a conversational admin console ("add these books, draft descriptions") without rebuilding forms; ~zero hosting cost since it wraps the existing API | New protocol to learn; tool scoping must be conservative (read/write split, no deletes) so a misfired call can't destroy data; forms remain the fallback UI |
| 2026-07-04 | **Workload Identity Federation** (WIF) + runtime ADC | yogicam (CI) | Keyless GCP auth: GitHub Actions' per-run OIDC token is exchanged (via a per-project WIF pool + OIDC provider) for short-lived creds that impersonate the deployer SA — no downloadable key. Paired with the SSR runtime using ADC (its Cloud Run runtime SA) instead of an injected `FIREBASE_SERVICE_ACCOUNT` key. | Ends the recurring dead-SA-key failure that broke beta then prod deploys ("Failed to authenticate"); nothing long-lived to rotate/expire/leak; branch-scoped trust (prod CI auth only from `master`) is tighter than a key ever was. Google's recommended approach, supersedes the plain `google-github-actions/auth` key-file row above. | More one-time GCP setup (pool/provider/IAM per project); attribute-mapping/condition is fiddly the first time; an org policy could block external identity pools; runtime `createSessionCookie` needs the runtime SA to hold Token Creator (signBlob) + `firebaseauth.admin`. |
| 2026-07-26 | **Hugging Face** | Nutrition (recipe cards) | Hub for models, datasets and Gradio Spaces; the MCP connector makes Spaces callable as tools | Gave a hosted image model with no local GPU, no API key plumbing, and no per-image billing | Spaces cold-start and can queue; generated files sit on short-lived `*.hf.space` URLs, and Anthropic's cloud sandbox allowlist blocks the domain — image bytes must be fetched on-computer |
| 2026-07-26 | **FLUX.1-Krea-dev** | Nutrition (recipe cards) | Photorealistic text-to-image model tuned to avoid the glossy over-rendered "AI look" | Food photography that reads as real; fixed seed + fixed params make every card image reproducible and refreshable | Slower than turbo models (~24 steps); prompt-length sensitive (~60-70 words); no text rendering, hence the "No text" clause |
| 2026-08-23 | **date-fns-tz** (`^2.0.1`) | yogicam (web-api, class schedule) | IANA timezone conversion library; companion to `date-fns`, already used in `web/` | Classes store a wall-clock time + IANA zone (Cameron teaches across timezones), so DST-safe conversion to a real instant is the base every downstream feature (conflict detection, sorting, class status) derives from | One more dep, but hand-rolled DST math is a known bug source and the schedule is business-critical; pinned to `^2.x` because v3 renamed the API (`fromZonedTime` vs `zonedTimeToUtc`) and requires `date-fns` v3+, while the sibling `web/` project is pinned to `date-fns@^2.30.0` |
| 2026-10-14 | **Flutter desktop targets** (macOS / Windows / Linux runners) | hover-define (desktop) | Flutter's official desktop embeddings; `flutter create --platforms=macos,windows,linux` ([learn more](https://docs.flutter.dev/platform-integration/desktop)) | One Dart codebase for a cross-OS tray/popup lookup app, reusing the Riverpod + Drift house pattern; beat Tauri (Rust) and Electron (~100 MB, off-stack) | Thinner plugin ecosystem than mobile; each OS needs its native toolchain (Xcode, Visual Studio C++, GTK dev libs); Windows/Linux runners are C/C++ |
| 2026-10-14 | **window_manager** (leanflutter, `^0.5.x`) | hover-define (desktop) | Flutter desktop window control: frameless, always-on-top, skip-taskbar, show/hide, setPosition ([learn more](https://pub.dev/packages/window_manager)) | The popup's appear-at-cursor / dismiss behaviour is the core UX; de-facto Flutter desktop window plugin | Single-org community maintenance; no macOS non-activating `NSPanel` (focus stealing → may need a small runner patch); no positioning on Wayland |
| 2026-10-14 | **hotkey_manager** (leanflutter, `^0.2.3`) | hover-define (desktop) | System-wide global hotkey registration (Carbon `RegisterEventHotKey` / Win32 `RegisterHotKey` / keybinder) ([learn more](https://pub.dev/packages/hotkey_manager)) | The select + hotkey trigger; wrapped behind `TriggerService` so it can be swapped for own platform channels | Last published ~2 years ago (maintenance risk); Linux needs `libkeybinder-3.0` and is X11-only |
| 2026-10-14 | **tray_manager** (leanflutter) | hover-define (desktop) | Menu-bar / system-tray icon + menu for Flutter desktop ([learn more](https://pub.dev/packages/tray_manager)) | Background agent app needs a home for Settings, Vocab, Pause, Quit | Same single-maintainer risk; GNOME needs the AppIndicator extension for tray icons |
| 2026-10-14 | **screen_retriever** (leanflutter) | hover-define (desktop) | Cursor position + display bounds/scale factors; transitive dep of window_manager ([learn more](https://pub.dev/packages/screen_retriever)) | Place the popup next to the cursor, clamped to the correct monitor | Physical↔logical px conversion on mixed-DPI setups is on us; no global cursor on Wayland |
| 2026-10-14 | **Synthetic copy + clipboard restore** (custom platform channels) | hover-define (desktop) | Native selection capture: Swift `CGEvent` ⌘C (macOS), C++ `SendInput` Ctrl+C (Windows), GTK PRIMARY-selection read (Linux), with clipboard save/restore ([learn more](https://docs.flutter.dev/platform-integration/platform-channels)) | Only cross-app way to get the user's selected text without per-app accessibility work; ~100 lines owned beats stale wrappers (`screen_text_extractor`) | Briefly uses the clipboard (rich/image contents may not restore perfectly); needs macOS Accessibility permission + unsandboxed build; fails against elevated Windows apps |
| 2026-10-14 | **Free Dictionary API** (`api.dictionaryapi.dev`) | hover-define (desktop) | Free, keyless REST English dictionary (phonetics, senses, examples) from Wiktionary-derived data ([learn more](https://dictionaryapi.dev/)) | Primary online definition source; richer than WordNet with no key or billing | No SLA or published rate limits, donation-funded; CC BY-SA content; mitigated by WordNet fallback + local cache |
| 2026-10-14 | **Open English WordNet** (bundled SQLite) | hover-define (desktop) | Maintained CC-BY-4.0 fork of Princeton WordNet: lemmas, glosses, examples, morphological exceptions ([learn more](https://en-word.net/)) | Instant offline backup when the network is slow/missing; exception lists give lemmatization for free | Adds ~15–35 MB; terse academic glosses, no slang, few proper nouns; needs a build-time conversion script |
| 2026-10-14 | **launch_at_startup** (leanflutter) | hover-define (desktop) | Registers a Flutter desktop app as a login item on macOS/Windows/Linux ([learn more](https://pub.dev/packages/launch_at_startup)) | Lookup app should be ready in the tray after login | Another single-maintainer plugin; per-OS manual alternative exists (SMAppService / registry Run key / `.desktop` autostart) |
| 2026-10-22 | **macOS Services** (`NSServices` + Swift `servicesProvider`) | hover-define (desktop) | macOS system feature that adds an app's action to the right-click → Services menu for selected text and hands the text straight to the app ([learn more](https://developer.apple.com/documentation/appkit/nsapplication/servicesprovider)) | Right-click "Define with Hover Define" in any Cocoa app or Chrome; receives the selection directly, so no Accessibility permission, no synthetic ⌘C and no clipboard use. No new dependency (Info.plist + ~40 lines of Swift in the Flutter runner) | macOS only (no Windows/Linux equivalent, so the hotkey stays primary); placement under the Services submenu is macOS's choice; some Electron/terminal apps don't offer it; registration is cached (install to /Applications, `pbs -update`) |
| 2026-10-22 | **Anthropic CLI (`ant`) OAuth sign-in** | hover-define (desktop, P2) | Anthropic's official CLI; `ant auth login` signs in through the browser and stores a profile, and `ant auth print-credentials --access-token` mints short-lived OAuth tokens sent as `Authorization: Bearer` + `anthropic-beta: oauth-2025-04-20` ([learn more](https://github.com/anthropics/anthropic-cli)) | "Sign in with Anthropic" in Hover Define's Settings without copying an API key. The API can't create keys (Admin API only lists/updates them), so this beat a copy-a-key clipboard flow; a pasted key stays as the fallback | Needs the CLI installed (`brew install anthropics/tap/ant`, then clear quarantine); a GUI app must locate the binary itself (no shell PATH); the app shells out per token refresh; refresh tokens hard-expire, so re-sign-in is needed eventually; a set `ANTHROPIC_API_KEY` shadows profiles for the CLI |
| 2026-10-22 | **crypto** (`^3.0.7`, dart-lang) | hover-define (desktop, P2) | Dart team's official hashing package (SHA-256 etc.) ([learn more](https://pub.dev/packages/crypto)) | Key the Explain cache by SHA-256 of the normalized passage so the passage text itself is never stored on disk; already resolved transitively (sqlite3, uuid), so declaring it adds no download. Beat a hand-written SHA-256 and a non-crypto FNV hash (collision risk) | Tiny, stable, first-party; only a direct-dependency declaration — keep the version aligned with the transitive one |
| 2026-11-10 | **Angular** | Talon Verify assessment (C#/Angular/EF Core) | Google's opinionated TypeScript front-end framework with built-in components, DI, routing, forms and RxJS-based `HttpClient` ([learn more](https://angular.dev)) | Required by the Talon Verify technical assessment (claims list view for adjusters); already used before, so logged for provenance. The assessment mandates it; it was not chosen over React | Heavier and more opinionated than React; RxJS/observables and NgModule-vs-standalone conventions add a learning curve |
| 2026-11-10 | **Entity Framework Core** | Talon Verify assessment (C#/Angular/EF Core) | Microsoft's ORM for .NET: maps C# classes to tables and queries through LINQ, with change tracking and migrations ([learn more](https://learn.microsoft.com/ef/core/)) | Required by the Talon Verify technical assessment (backend filtering and ranking on claims data); already used before, so logged for provenance. Dapper stays the house micro-ORM for raw-SQL work | Less SQL control than Dapper; easy to hit N+1 queries or client-side evaluation without `Include`/projections and `AsNoTracking` |
| 2026-12-07 | **Supabase Realtime** (`postgres_changes`) | Chapters (two-way iPhone ↔ Mac sync) | Supabase's WebSocket service that streams Postgres row changes to subscribed clients, filtered by RLS ([learn more](https://supabase.com/docs/guides/realtime/postgres-changes)) | Cam asked for instant sync between devices. Realtime is already part of the Supabase backend, so it adds no service; it beat polling (slow, wasteful) and FCM pushes (more moving parts). Events only nudge a normal pull, and their payloads are ignored, so there is still one merge path | The socket can drop silently, so a 5-min fallback poll stays. Tables must be in the `supabase_realtime` publication or no events arrive. Each signed-in device holds a persistent connection |
| 2026-12-07 | **image** (`^4.13.1`, Dart) | Chapters (macOS photos) | Pure-Dart image decode/resize/encode library ([learn more](https://pub.dev/packages/image)) | `image_picker` on macOS ignores `maxWidth`/`imageQuality`, so Mac-picked photos were stored and synced full size; this shrinks them on-device to 1200px JPEG-70 like the phone. Already a transitive dependency; beat `flutter_image_compress` (native plugin, weaker macOS support) and a hand-written Swift channel | Encoding is CPU-heavy, so it runs in `compute()`. It can't decode HEIC, so decode goes through Flutter's `ui` codec first and only the JPEG encode uses `image` |
| 2026-12-15 | **Map-reduce summarization** (pattern) | Chapters (on-device chapter generation) | Summarize a long text by splitting it into chunks that fit the model's window, summarizing each chunk on its own (map), then merging the partial summaries into one (reduce) ([learn more](https://en.wikipedia.org/wiki/MapReduce)) | Chapters used to send only the first 250 characters of up to 30 pages. The on-device model (Qwen2.5-1.5B, 1,024-token window) can't read a whole period at once, so each page is chunked and turned into short private notes, and the notes are merged into one digest. Every page is read in full, and only the digest goes to the server. It beat raising the truncation limit (still drops text) and sending whole pages (breaks the rule that plaintext never leaves the device) | Many more model calls, so the first run on a long period is slow; per-page notes are cached encrypted, keyed by a page signature, so later runs only re-read edited pages. Each step loses some detail, so the merge keeps ranked counts and quote slots rather than prose |
| 2026-12-15 | **flutter_gemma_mediapipe** (`^1.0.9`) + **flutter_gemma_litertlm** (`^1.8.6`) | Chapters (on-device model on phone and Mac) | Inference engines for flutter_gemma 1.x, which ships none of its own: MediaPipe runs `.task` models on iOS/Android; LiteRT-LM runs `.litertlm` models on Android, iOS and desktop via `dart:ffi` ([learn more](https://pub.dev/packages/flutter_gemma_litertlm)) | Needed for the approved flutter_gemma 0.11 → 1.11.4 upgrade that lets the Mac run the same Qwen 2.5 1.5B model as the phone. MediaPipe keeps the phone's proven `.task` file unchanged; LiteRT-LM is the only desktop engine. Kept flutter_gemma 1.11.4 rather than its successor `flutter_edge_ai` 2.x (bigger migration) | All three are final releases: the family continues as `flutter_edge_ai`, so a migration comes eventually. LiteRT-LM's build hook can't be scoped to macOS, so its native libraries also ship in phone builds (~45 MB Android, ~14 MB iOS, compressed). macOS needs Apple Silicon, a Podfile build phase and `disable-library-validation` |
| 2026-12-16 | **OpenSSL** (CLI) | Chapters (mTLS certificates) | The standard command-line toolkit for keys and X.509 certificates: makes private keys, certificate authorities, and signed server/client certificates ([learn more](https://docs.openssl.org/master/man1/openssl/)) | Creates Chapters' private CA plus the server and app client certificates for mTLS, scripted in `chapters-web-api/scripts/generate-mtls-certs.sh` | Flags differ between OpenSSL 3 and macOS's built-in LibreSSL; the CA private key must be stored offline, and certificates expire and need rotating |
| 2026-12-16 | **Certificate pinning** (pattern) | Chapters (app → chapters-web-api) | The app trusts only a specific certificate or CA for its server instead of every public CA on the device ([learn more](https://owasp.org/www-community/controls/Certificate_and_Public_Key_Pinning)) | With mTLS, a certificate any public CA issued for the host is refused, so traffic can't be intercepted by a mis-issued or proxy certificate | Server and app must switch together; rotating the CA or an expired pin breaks old builds until they update |
| 2026-12-18 | **Java** | Ephesians (year-5 software goals, career) | Statically typed, object-oriented JVM language; the base for Spring Boot ([learn more](https://dev.java/learn/)) | A year-5 Ephesians goal: Java/Spring Boot backend depth for enterprise roles, where it is one of the most requested backend stacks. Close in feel to C#, so .NET experience carries over | Not yet used in a project; more boilerplate than TypeScript, and the JVM build tooling (Maven or Gradle) is new to learn |
| 2026-12-18 | **Spring Boot** | Ephesians (year-5 software goals, career) | Opinionated framework for building production Java services and REST APIs on Spring, with auto-configuration and embedded servers ([learn more](https://spring.io/projects/spring-boot)) | Paired with Java as the backend goal; planned as the backend of a Spring Boot + Angular + AWS portfolio project | Not yet used in a project; annotation "magic" and auto-configuration can hide what's happening; large ecosystem (Spring Data, Spring Security) to learn |
| 2026-12-18 | **AWS** (Amazon Web Services) | Ephesians (year-5 software goals, career) | Amazon's cloud platform: compute, storage, databases, networking and managed services ([learn more](https://docs.aws.amazon.com/)) | A year-5 Ephesians goal and the most common cloud in job listings; complements the GCP/Firebase work already in the stack. AWS certification is a possible measuring stick | Not yet used in a project; huge service catalog and IAM have a steep learning curve; costs need watching (set budgets and alerts) |
| 2026-12-18 | **SQL Server** | Portfolio plan (Everyday To-Do List rebuild) | Microsoft's relational database, the usual pairing for .NET in enterprise teams ([learn more](https://learn.microsoft.com/en-us/sql/sql-server/)) | Cam chose it for the React + .NET + SQL Server portfolio project, to go deeper on SQL (indexes, query plans, window functions); Postgres is already known via Supabase | Hosting is an open question (Azure SQL or Amazon RDS); heavier to run locally than Postgres, use the Docker image; T-SQL differs from Postgres in places |
| 2026-12-18 | **xUnit** | Portfolio plan (Everyday To-Do List API) | The most widely used .NET test framework, used by the ASP.NET Core team ([learn more](https://xunit.net/)) | Unit and integration tests for the .NET API; picked over NUnit and MSTest as the default in current .NET templates and docs | New attribute style (`[Fact]`, `[Theory]`) and no per-test setup methods (constructor instead) compared with Jest habits |
| 2026-12-18 | **JUnit 5** | Portfolio plan (Angular + Spring Boot + AWS project) | The standard Java test framework, included in Spring Boot's test starter ([learn more](https://junit.org/junit5/)) | Comes with Spring Boot, so it is the default for testing the Spring Boot API | Spring's test slices and context loading can make tests slow if overused; Mockito is the usual companion for mocks |
| 2026-12-18 | **AWS CDK** | Portfolio plan (Angular + Spring Boot + AWS project) | AWS Cloud Development Kit: defines AWS infrastructure in TypeScript or Java and deploys it through CloudFormation ([learn more](https://docs.aws.amazon.com/cdk/)) | Infrastructure as code for the AWS project in a language already known, instead of clicking through the console; chosen over Terraform to stay AWS-native for the cert | AWS-only; CloudFormation errors and stack rollbacks can be slow to debug; watch costs on deployed stacks |
| 2026-12-18 | **Mermaid** | Portfolio plan (README architecture diagrams, all repos) | Diagrams written as text in Markdown that GitHub renders automatically ([learn more](https://mermaid.js.org/)) | Architecture and flow diagrams that live in the README and change with the code, with no image files to keep in sync | Limited layout control; complex diagrams get cramped; rendering differs slightly between GitHub and other viewers |
| 2026-12-21 | **PGlite** (`@electric-sql/pglite` `0.4.6`, dev-only) | Everyday (database rule tests) | Real Postgres compiled to WebAssembly, running inside Node with no server ([learn more](https://pglite.dev)) | Tests migrations, row-level security and triggers in about a second, away from the live project; beat Docker + Supabase CLI (Docker isn't installed on this Mac) and testing on the live database | Not Supabase: `auth.users`, `auth.uid()` and the roles need small stand-ins. Each release line has its own Postgres version, so pin one that matches production (0.4.x is 17, 0.5.x is 18, 0.6.x is 19). One connection, so it can't test two sessions at once |
| 2026-12-22 | **App Intents** (Siri / Shortcuts) | Chapters (voice Pages) | Apple's Swift framework for exposing app actions to Siri, Shortcuts and Spotlight; an `AppShortcutsProvider` registers spoken phrases ([learn more](https://developer.apple.com/documentation/appintents)) | "Hey Siri, talk a page in Chapters" opens the app straight into recording; Siri hears only the phrase, never the Page | iOS 16 / macOS 13+; phrases must contain the app name; Swift-only, so it lives in the Runner targets |
| 2026-12-22 | **Sealed box / ECIES** (pattern) | Chapters (voice inbox) | Encrypt to someone's public key with a throwaway key pair per message (ECDH → HKDF → AES-GCM), so the sender can lock but never unlock ([learn more](https://en.wikipedia.org/wiki/Integrated_Encryption_Scheme)) | Lets home speakers add Pages while holding no key that can read anything; built from P-256 ECDH + HKDF + AES-GCM already in `pointycastle` | No sender authentication on its own (paired device tokens cover that); a lost private key loses the inbox |
| 2026-12-23 | **Apple Vision** (text recognition: `VNRecognizeTextRequest` / `RecognizeTextRequest`) | Everyday (Stage 3 handwriting-reading prototype) | Apple's built-in, on-device framework that finds and reads text in images, including handwriting ([learn more](https://developer.apple.com/documentation/vision/recognizing-text-in-images)) | Reads photographed paper to-do pages on the phone, free, with nothing leaving the device (P3); called from Flutter through a small Swift platform channel. Tried before cloud OCR (Google Cloud Vision, Azure) or a self-hosted model (Qwen-VL, PaddleOCR-VL) | Built for printed text first, so handwriting accuracy varies a lot by writer (the prototype measures it on Cam's pages); gives lines and boxes, not structure, so bullet/dash/triangle levels come from our own layout logic; Apple-only, Swift-only |
| 2026-12-23 | **qr_flutter** | e2ee-kit (add a device) | Pure-Dart widget that draws QR codes ([learn more](https://pub.dev/packages/qr_flutter)) | The existing device shows a one-time link QR so a new device can join without typing anything; no native code, smallest option; beat hand-drawing QR | Payload is visible to any camera pointed at the screen, so the kit keeps it one-time and 5-minute |
| 2026-12-23 | **mobile_scanner** | e2ee-kit (add a device) | Camera barcode/QR scanner for Flutter on iOS, Android and macOS ([learn more](https://pub.dev/packages/mobile_scanner)) | The new device scans the link QR; maintained and covers macOS; beat `qr_code_scanner` (unmaintained) | Native piece adds build size; needs camera permission strings (`NSCameraUsageDescription`, macOS camera entitlement) |

---

## ❓ Proposed / Pending Approval

> Technologies Claude has suggested but I haven't greenlit yet. Cleared after decision.

| Technology | Project | What it is | Why proposed | Status |
|-----------|---------|------------|--------------|--------|
| **Cloudflare Stream** | Chorus | Video upload → transcode → adaptive HLS + thumbnails, with resumable (tus) direct browser uploads | Only new service the Chorus design needs; offloads the entire video pipeline | Planned — not yet wired (Chorus is pre-build) |

---

## 🚫 Avoid / Bad Experiences

> Patterns or tools I've tried and don't want re-introduced without a strong reason.

*(add as needed)*

---

## 🗂 Domain Index

| Domain | Key Technologies |
|--------|----------------|
| Full-Stack Web | React, Next.js, TypeScript, NestJS, Node/Express, FastAPI, Tailwind |
| Mobile | Flutter, Riverpod, Drift, go_router, .NET MAUI Blazor Hybrid, Swift/watchOS |
| GIS / Mapping | Mapbox, Google Maps/Places, ArcGIS Runtime SDK, geolocator |
| AI / Agents | Claude API, Claude Code, CrewAI, OpenAI, Voyage AI, flutter_gemma, Promptfoo, WhisperKit |
| AI / Image Gen | Hugging Face, FLUX.1-Krea-dev |
| Data & Sync | PostgreSQL/Supabase, Firebase RTDB/Firestore, SQLite/Drift, Redis, PowerSync |
| Backend-as-a-Service | Supabase, Firebase |
| DevOps / Hosting | Git/GitHub, GitHub Actions, Docker, Fly.io, Vercel, Firebase Hosting |
| Testing | Jest, Vitest, Playwright, flutter_test, XCTest, Promptfoo |
| Auth | Supabase Auth, Firebase Auth, OAuth 2.0, HMAC tokens, REST |
| Payments / Comms / Analytics | Stripe, Resend, Twilio, Mixpanel, Spotify, MindBody |

---

*Last updated: 2026-12-23 | Maintained by Cam + Claude (Everyday Stage 3: Apple Vision; e2ee-kit design)*
