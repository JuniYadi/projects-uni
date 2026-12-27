# AGENTS.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

UniVPN — Expo SDK 56 app for iOS/Android (VPN client). Built with Expo Router (file-based navigation), in-house UI components, and Zustand for state.

## Commands

```sh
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

### Monorepo (`bun workspaces`)
```
<repo-root>/
  apps/mobile/    ← this app
  packages/
  docs/
```

### Routing (Expo Router — file-based under `src/app/`)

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

| Store | Key state |
|-------|-----------|
| `authStore` | subscriptionId, token, status (idle/loading/valid/invalid/revoked/error) |
| `connectionStore` | profile, status, startTime, elapsed, bytes up/down |
| `profileStore` | profiles[], filteredProfiles[], activeFilter, regions |
| `settingsStore` | autoConnect, killSwitch, preferredProtocol, dnsServer, persisted to expo-secure-store |

Stores call the real API through `src/services/api.ts`. `profileStore` uses `MOCK_PROFILES` only when `EXPO_PUBLIC_SKIP_AUTH=1`.

### Key patterns

- **Components**: in-house components in `src/components/ui/`. Reuse these before adding a new one.
- **Styles**: most screens use React Native `style` with `src/constants/theme.ts`; only a few files use NativeWind `className`. Global CSS is `src/global.css`.
- **Platform files**: `.web.tsx` variants for web-specific component implementations (`animated-icon`, `app-tabs`, `use-color-scheme`).
- **Auth**: `expo-secure-store` for token persistence. Dev bypass via `EXPO_PUBLIC_SKIP_AUTH=1` env var.
- **Navigation**: `Tabs` from `expo-router/ui` with the custom `TabBar` in `src/components/ui/tab-bar.tsx`.
- **VPN types** in `src/types/vpn.ts`: `VpnProfile`, `ConnectionInfo`, `FilterState`, `AppSettings`, `VpnProtocol`, `ConnectionStatus`.
- **Theme** in `src/constants/theme.ts` and `src/theme/colors.ts`.

### Important gotchas

- Always reference [Expo SDK 56 docs](https://docs.expo.dev/versions/v56.0.0/) before writing code — API surface changes between SDK versions.
- `lightningcss` is pinned to `1.30.1` in root `package.json` overrides — bundling breaks on newer versions.
- `react-compiler` is enabled via `experiments.reactCompiler: true` in app.json.
- Native prebuild outputs (`/ios`, `/android`) are gitignored — run `npm run ios` or `npm run android` to generate them.
- Worktree-based development is preferred for feature work (isolates native builds).
