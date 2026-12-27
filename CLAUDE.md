# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

UniVPN — multi-platform VPN client. Monorepo with a mobile app (Expo SDK 56) and shared packages.

## Commands

```sh
# Work from the mobile app directory
cd apps/mobile

# Start dev server
npm start

# Run on device/emulator (prebuilds native projects)
npm run ios
npm run android

# Run in web browser
npm run web

# Lint (expo lint)
npm run lint
```

Tests use `bun:test`; there is no `test` script. Run one file with `bun test <file>`.

## Architecture

### Monorepo (`bun workspaces` in root `package.json`)

```
<root>/
  apps/
    mobile/          ← Expo SDK 56 app
    desktop/         ← Electron + Vite + React app (macOS, Windows)
  packages/
    api/             ← @univpn/api: API client
    shared/          ← @univpn/shared: types, enums, validation, formatters, analytics
    vpn-core/        ← @univpn/vpn-core: VPN logic over the API client and platform driver
    vpn-platform/    ← @univpn/vpn-platform: macOS and Windows drivers
  docs/RELEASE_WORKFLOW.md
```

### Mobile app structure (Expo Router — file-based under `src/app/`)

```
src/app/
  _layout.tsx        Fonts, theme, auth restore, analytics, root Stack
  index.tsx          AuthGate: redirects to /(main)/home, /(auth)/login or /(auth)/revoked
  _error.tsx         Fallback error screen
  (auth)/            login, qr-scan, vpn-permission, expired, revoked
  (main)/
    _layout.tsx      Tabs: home, locations, settings (final)
    home/index.tsx
    locations/index.tsx
    settings/        index, akun, detail-koneksi, lanjutan, whitelist, log
```

### State (Zustand stores in `src/stores/`)

| Store | Key state | Persistence |
|-------|-----------|------------|
| `authStore` | subscriptionId, token, status (idle/loading/valid/invalid/revoked/error) | `expo-secure-store` |
| `connectionStore` | profile, status, startTime, elapsed, bytes up/down | None (ephemeral) |
| `profileStore` | profiles[], filteredProfiles[], activeFilter, regions | None (fetched) |
| `settingsStore` | autoConnect, killSwitch, preferredProtocol, dnsServer | `expo-secure-store` (JSON) |

Stores call the real API through `src/services/api.ts`. `profileStore` uses `MOCK_PROFILES` only when `EXPO_PUBLIC_SKIP_AUTH=1`.

### Shared package (`packages/shared/`)

Types, enums, zod validation, and utilities shared between mobile and desktop:
- `src/types/` — `vpn.ts`, `connection.ts`, `subscription.ts`, `api.ts`
- `src/enums/` — `protocol.ts`, `status.ts`
- `src/validation/` — `subscription.ts`, `config.ts` (zod schemas)
- `src/constants/` — `api.ts` (endpoint URLs, timeouts)
- `src/utils/` — `formatters.ts`

### Key UI & styling patterns

- **Components**: in-house components in `src/components/ui/`. Reuse these before adding a new one.
- **Styles**: most screens use React Native `style` with `src/constants/theme.ts`; only a few files use NativeWind `className`. Global CSS is `src/global.css`.
- **Theme**: `src/constants/theme.ts` (light/dark Colors, Fonts, Spacing) and `src/theme/colors.ts` (Expo Router `Color.ios.*` / `Color.android.*` platform colors).
- **Platform files**: `.web.tsx` variants for web where native APIs differ (`animated-icon`, `app-tabs`, `use-color-scheme`).
- **Navigation**: `Tabs` from `expo-router/ui` with the custom `TabBar` in `src/components/ui/tab-bar.tsx`.
- **Auth**: `expo-secure-store` for token persistence. Dev bypass via `EXPO_PUBLIC_SKIP_AUTH=1` in `.env`.

### Important gotchas

- **SDK 56**: Expo SDK 56. Always check [Expo SDK 56 docs](https://docs.expo.dev/versions/v56.0.0/) — API changes between SDK versions.
- **`lightningcss` pinned**: Pinned to `1.30.1` in root `package.json` overrides — bundling breaks on newer versions.
- **React Compiler**: Enabled via `experiments.reactCompiler: true` in app.json. Code must be compiler-safe (no stale closures).
- **Native prebuilds**: `/ios` and `/android` are gitignored — run `npm run ios`/`npm run android` to generate them.
- **Worktree-based development** preferred for feature work (isolates native builds).
- **Ponytail mode**: Codebase uses `ponytail:` comments for deliberate simplifications (mock data, placeholder APIs, deferred features). Don't fill these in unless explicitly asked.
