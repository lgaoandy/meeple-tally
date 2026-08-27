# Week 1 · Monday — what you should have learned

Session goal: get a TypeScript Expo app onto a phone. Not lists, navigation, or domain types.

## The host model

On the web, Chrome loads JS from Vite. Here, **Expo Go** loads JS from **Metro**.

- **This repo** is the app (`App.tsx` is the screen in the weekday Expo scaffold).
- **Metro** (`npx expo start`, port 8081) is the bundler.
- **Expo Go** is the native shell that runs that bundle. It is not the project.

**Expo** is the toolchain (TypeScript, Metro, a known set of native APIs). **Bare React Native** would mean you own `ios/` and `android/` and rebuild native code yourself. Weekdays stay in JS/TS on Expo.

Expo Go is pinned to **one SDK**. This learning scaffold is **SDK 57**. The Play Store / App Store copy of Expo Go can be older, which is why “latest from the store” can still fail. Install the matching build from [expo.dev/go](https://expo.dev/go) (Android) or [sign.expo.dev](https://sign.expo.dev/) (iPhone, SDK 55+).

## How the files map to the web

| File | Web analog |
|---|---|
| `index.ts` | `main.tsx` — registers the root, no `createRoot` / DOM |
| `App.tsx` | Root UI. `View` ≈ `div`, `Text` ≈ `p`/`span` |
| `app.json` | Name, icons, orientation — not a bundler config |
| `tsconfig.json` | `"strict": true` on top of Expo’s base config |
| `StyleSheet.create` | A CSS module: named style objects, no cascade, no `className` |

Every visible string must live in `Text`. Default flex direction is **column**, not row. `flex: 1` on the root `View` fills the screen.

## The edit loop

Save `App.tsx` → Fast Refresh → Expo Go updates. Same idea as Vite HMR. You do not reinstall Expo Go for ordinary UI changes.

`npm run typecheck` (`tsc --noEmit`) is the weekday typecheck.

## What this session was not

You did not learn React Native layout in depth, TypeScript modeling, or navigation. Those start Tuesday (`GameCard` with `View` / `Text` / `StyleSheet`). Monday is **what is running, where the code lives, and how the phone gets it**.
