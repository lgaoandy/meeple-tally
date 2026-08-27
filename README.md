# Meeple Tally

Local-first board-game scorekeeper. This repo is also a **4-week project-based course** in React Native and TypeScript for someone who already knows React and JavaScript.

The point is transfer, not restart: keep React mental models, and replace the browser host with a native one.

## Time budget

About **20.5 hours** total.

| When | Time |
|---|---|
| Weekdays | 30–45 minutes |
| Weekends | 2 hours **combined** (not per day) |

**Weekday session:** 5 min mapping the web analog → 20–30 min building one slice on a device → 5 min `tsc` + one journal line.

**Weekend session:** stitch weekday slices, fix the bug that only appears when they meet, skim next week.

A session without a running app does not count. Stuck 10 minutes: stop and ask. No `any`.

## How to view the app

This is not a website. Metro bundles JS; **Expo Go** runs it.

1. `npx expo start` (or `pnpm dev:mobile` in this monorepo).
2. Install Expo Go that matches the project **SDK** (this scaffold is SDK 57). The App Store / Play Store app can lag; use [expo.dev/go](https://expo.dev/go) if you see “Project is incompatible with this version of Expo Go”.
3. Open `exp://<your-lan-ip>:8081` in that Expo Go.

Save a file → Fast Refresh → the phone updates (same idea as Vite HMR).

## Web → native

| You already do this | On React Native |
|---|---|
| `<div>`, CSS flex, Tailwind | `View` + `StyleSheet` (flex **column** by default) |
| `<p>` / raw strings | Every string in `<Text>` |
| `<button onClick>` | `Pressable` (no hover) |
| `<input>` | `TextInput` + `KeyboardAvoidingView` |
| React Router / Next app dir | Expo Router file routes; pass **ids**, not objects |
| `localStorage` | AsyncStorage (async; JSON is `unknown` until validated) |

## Four weeks

### Week 1 — Boot the app and the type model

**Ship:** a typed list of board games on the phone. You can explain every file you added.

| Day | Build | Learn |
|---|---|---|
| Mon | Scaffold Expo + TS; change home text; Fast Refresh | Expo vs bare RN; folders; `strict`; Expo Go |
| Tue | Game row: `View` + `Text` + `StyleSheet` | Strings in `Text`; column flex default |
| Wed | Typed `GameCard`; pressed style | `Pressable` vs `<button>`; hit targets |
| Thu | `Game`, `Player`, `Session` types; mock 3 games | interfaces, unions, no `any` |
| Fri | `FlatList` of mock games; empty state | Virtualization vs `.map()` |
| Weekend | Polish list; Catan, Azul, Ticket to Ride | Integrate slices; zero `any` |

Notes: [Week 1 Monday recap](docs/learning/week-01-monday.md)

### Week 2 — Navigation and the live score loop

**Ship:** start a session, add at least two players, tap scores. Totals update. In-memory only.

| Day | Build | Learn |
|---|---|---|
| Mon | Expo Router: list → `game/[id]` | File routes, `_layout.tsx` stack |
| Tue | New session form; 2+ names to start | `TextInput`; keyboard avoiding |
| Wed | `useGameSession` hook | Generic hooks; immutable updates |
| Thu | Play screen: +/- and running totals | Fat-finger layout; `hitSlop` |
| Fri | Typed route params (`sessionId`) | Serializable navigation state |
| Weekend | Full loop; fix keyboard covering inputs | Safe area + keyboard |

### Week 3 — Persistence, history, and winners

**Ship:** kill the app and reopen; history; completing a game ranks players.

| Day | Build | Learn |
|---|---|---|
| Mon | Save/load `Session[]` | AsyncStorage; JSON is not a type |
| Tue | History: All / Active / Completed | Discriminated `SessionStatus` |
| Wed | Type guard + `Result<T>`; corrupt JSON fixture | `unknown` → narrow; exhaustive switch |
| Thu | `rankPlayers` (highest vs lowest wins; ties) | Pure functions; `Readonly` |
| Fri | Complete-game modal | RN `Modal` vs `<dialog>` |
| Weekend | Process-death round trip | Persistence only counts after a kill |

### Week 4 — Native polish and v1

**Ship:** light/dark, haptics, shareable scorecard, usable hit targets. A friend could score a real game.

| Day | Build | Learn |
|---|---|---|
| Mon | Typed theme + `useColorScheme` | Theme is a JS object, not CSS variables |
| Tue | `Platform.select`; haptics on score tap | iOS and Android share a tree |
| Wed | `Share.share` scorecard | Native share sheet |
| Thu | A11y labels; ~44pt tap area | A11y is first-class |
| Fri | List perf if it janks | JS thread vs UI thread |
| Weekend | Bug bash a real game; one stretch (undo) | Ship. Store submit is after this plan. |

## v1 definition of done

Pick a game, add players, tap scores, survive an app kill, show a ranking, share a text scorecard. TypeScript is strict. No `any` in `src/`. You can explain, in web terms, why each RN API exists.

## Out of scope for these 20 hours

- Bare RN / writing Java or Objective-C
- Redux, RTK, MobX
- NativeWind on day 1 (StyleSheet first; NativeWind is a week 4 stretch)
- Detox, push notifications, App Store submit
- Reanimated / Skia / complex gestures

## Repo layout

This GitHub project is a pnpm workspace:

- `apps/mobile` — Expo app
- `packages/domain` — shared types
- `docs/learning` — session recaps
