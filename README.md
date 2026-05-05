# Pluto — Multi-Tenant HRMS

A cross-platform Human Resource Management System built with Expo and React Native, backed by a FastAPI service. Supports iOS, Android, and web from a single codebase.

## Stack

| Layer | Technology |
|---|---|
| Framework | Expo SDK 54 / React Native 0.81.5 |
| Language | TypeScript 5.9 (strict) |
| Routing | Expo Router v6 (file-based, typed routes) |
| UI Runtime | React 19 with New Architecture enabled |
| State | Zustand |
| HTTP | Axios with tenant interceptor |
| Auth storage | expo-secure-store |
| Offline queue | @react-native-async-storage/async-storage |
| Push notifications | expo-notifications |
| Animations | react-native-reanimated v4 |
| Backend | FastAPI (separate repo) |

## Prerequisites

- Node.js 20+
- npm 10+ or Yarn 4+
- [Expo Go](https://expo.dev/go) on a physical device **or** Android Studio / Xcode for emulators
- (Optional) EAS CLI for production builds: `npm install -g eas-cli`

## Setup

```bash
# 1. Clone and enter
git clone <repo-url>
cd Pluto

# 2. Install dependencies
npm install

# 3. Copy env template and fill in values
cp .env.example .env

# 4. Start the dev server
npx expo start
```

Press `a` for Android emulator, `i` for iOS simulator, or scan the QR code with Expo Go.

### Reset to blank slate

```bash
npm run reset-project
```

Moves starter code to `app-example/` and creates a clean `app/` directory.

## Environment Variables

All client-side variables must be prefixed with `EXPO_PUBLIC_` to be embedded in the bundle.

| Variable | Description | Example |
|---|---|---|
| `EXPO_PUBLIC_API_URL` | FastAPI backend base URL | `http://localhost:8000` |
| `EXPO_PUBLIC_TENANT_ID` | Default tenant identifier for local dev | `dev-tenant-001` |

> **Never commit `.env` files.** Add secrets to EAS Secrets for production builds.

## Folder Structure

```
Pluto/
├── app/                        # Expo Router entry (currently starter)
├── src/
│   ├── app/                    # File-based routes (target structure)
│   │   ├── (auth)/             # Unauthenticated routes
│   │   │   ├── login.tsx
│   │   │   └── forgot-password.tsx
│   │   └── (app)/              # Protected routes (auth-gated layout)
│   │       ├── dashboard/
│   │       ├── employees/
│   │       ├── attendance/
│   │       ├── leave/
│   │       ├── payroll/
│   │       ├── recruitment/
│   │       ├── performance/
│   │       └── settings/
│   ├── components/             # Shared UI primitives
│   ├── hooks/                  # useAuth, useTenant, useEmployee, …
│   ├── services/               # Axios API calls per domain
│   ├── store/                  # Zustand slices
│   ├── utils/                  # Formatters, validators, token storage
│   └── constants/              # Roles, leave types, status enums
├── assets/
├── .env                        # Local env (git-ignored)
├── app.json
├── package.json
└── tsconfig.json
```

## Key Concepts

**Multi-tenancy** — Every API request carries the tenant ID injected by an Axios interceptor that reads from SecureStore. Switching tenants flushes the store and re-fetches.

**Auth flow** — JWT access token (short-lived) + refresh token (long-lived, SecureStore). Expo Router's root layout redirects unauthenticated users to `(auth)/login`. The Axios interceptor handles 401s and silently refreshes the token.

**RBAC** — Three roles: `super_admin`, `hr_manager`, `employee`. A `usePermission` hook gates UI elements and routes.

**Offline attendance** — Clock-in/out events are written to an AsyncStorage queue when offline and synced to the API when connectivity is restored.

## Scripts

| Command | Description |
|---|---|
| `npm start` | Start Expo dev server |
| `npm run android` | Open on Android emulator |
| `npm run ios` | Open on iOS simulator |
| `npm run web` | Open in browser |
| `npm run lint` | Run ESLint |
| `npm run reset-project` | Reset to blank Expo starter |
