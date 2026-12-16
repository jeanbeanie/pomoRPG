# PomoRPG design

How the app is put together and how the game works. For features and roadmap see README.md. For history see CHANGELOG.md.

## What it is

A pomodoro timer where a focus session is also an RPG run. Finish a session, earn XP, your adventurer's run gets tallied, and every 4th session ends in a boss fight.

- Frontend only: Vite + React 19 + TypeScript, no backend, no database
- One save object in `localStorage`
- Installable PWA, deployed to GitHub Pages under `/pomoRPG/`

## Module map

```
src/
  main.tsx              entry, registers the service worker
  App.tsx               all app state, all effects, all three screens
  hooks/useTimer.ts     countdown hook
  game/                 rules
    gameLogic.ts          XP per session
    character.ts          level, attack, speed, character XP
    simulateRun.ts        enemies, gold, character XP for one session
    bosses.ts             boss list, pomo counter, boss fight roll
    upgrades.ts           upgrade options
    streaks.ts            daily streak and best streak
    adventureLog.ts       entry text and persistence
  utils/
    storage.ts            save schema, migrations, load/update/write/reset
    sessionStorage.ts     session history over storage.ts
    alerts.ts             chime and OS notification
  components/           display, no game rules
  types/session.ts
```

Dependencies point one way: `App` uses `game`, `hooks`, `utils`, `components`. Components get their data as props, with one exception: `AdventureLog` loads its own entries through `loadAdventureLog`. `BreakSummary` imports types only. `game/character`, `game/simulateRun`, `game/gameLogic` and `game/upgrades` are pure. `game/bosses`, `game/adventureLog` and `game/streaks` read or write the save through `storage.ts`.

## Screens

`App.tsx` holds a single `mode` and renders one screen per value. No router.

```mermaid
stateDiagram-v2
    [*] --> home
    home --> focus: Start Focus Session
    focus --> break: timer hits 0
    focus --> home: End Session
    break --> home: Continue
    break --> focus: Continue, auto start on
```

| Screen | Shows |
|---|---|
| home | streaks, account XP, project name input, toggles (hardcore, dark mode, alerts), character stats, adventure log |
| focus | timer, start/pause/reset, boss meter, hardcore clean run status, End Session, auto start toggle |
| break | boss meter, hardcore break timer, `BreakSummary` (rewards, boss result, upgrade choice, Continue) |

## When a session completes

One `useEffect` in `App.tsx` fires when `secondsLeft === 0 && !isRunning && mode === "focus"`. In order:

1. XP reward: base 10, plus 10 if hardcore and the run is clean
2. Save the `PomoSession` (id, project, completedAt, xpEarned, duration)
3. Add the reward to account XP
4. `simulateRun` produces enemies, gold, character XP. Held in state, not applied yet
5. Write the adventure entry. Hardcore clean runs get a sentence appended
6. Increment the pomo counter. If it is now a multiple of 4, run `simulateBossFight` and log it
7. Generate upgrade options
8. `mode` becomes `break`
9. If alerts are on: chime plus OS notification
10. If hardcore: lock the break and start the 5 minute break timer

`finalizeBreakAndAdvance` runs on Continue, or when the hardcore break timer ends. It applies the chosen upgrade (first option if none chosen), adds the held character XP (this is when levels happen), clears the run state, then goes to `home` or auto starts the next focus session.

Two XP tracks exist. Account XP is added at step 3. Character XP is added at Continue.

## Game rules

| Rule | Value | Where |
|---|---|---|
| Account XP per session | 10 | `gameLogic.ts` |
| Clean run bonus (hardcore only) | +10 | `App.tsx` |
| Focus duration | 25 min | `App.tsx` |
| Hardcore break | 5 min | `App.tsx` |
| Enemies defeated | `floor(minutes * attack)` | `simulateRun.ts` |
| Gold | `floor(enemies * (5 + speed * 0.1))` | `simulateRun.ts` |
| Character XP | 2 per enemy | `simulateRun.ts` |
| XP per level | 50 | `character.ts` |
| Starting character | level 1, attack 1, speed 1 | `character.ts` |
| Upgrades | attack +1, speed +1, accountXpBoost +1 | `upgrades.ts` |
| Boss every | 4 sessions | `bosses.ts`, `App.tsx` |
| Boss fight | `attack + rand(0..2)` vs `boss.attack + rand(0..2)`, player wins ties | `bosses.ts` |
| Bosses | Candy the Caner (2), Consort Orc Bjork (3), Flippety Flop (6), picked at random | `bosses.ts` |

What this means today:
- At attack 1 one session is 25 enemies and 50 character XP, so exactly one level per session
- Level changes nothing, only attack and speed feed any formula
- Speed only affects gold, and gold is not saved
- Boss `hp` is defined and unused
- The boss interval 4 is written in `bosses.ts` and again in `App.tsx` (the `% 4`, `getBossProgress(4)`, `total={4}`)

Planned direction (not built yet):
- Level raises stats and also affects which bosses show up
- Speed feeds cosmetic upgrades
- Gold is saved and spent
- `accountXpBoost` is a permanent multiplier on account XP

## Persistence

`storage.ts` owns the save. Key: `pomorpg_save`. Other modules go through `loadSave` and `updateSave`, so new persisted data goes through those too.

`SaveDataV3`:

| Field | Written by |
|---|---|
| `xp`, `character`, `hardcoreEnabled`, `theme`, `notificationsEnabled` | `App.tsx`, one effect on change |
| `pomoCounter` | `bosses.ts` |
| `sessions` | `sessionStorage.ts`, oldest first, last 200 kept |
| `adventureLog` | `adventureLog.ts`, newest first, newest 200 kept |

`App` and the modules write different fields through `updateSave`, which loads, merges the patch, and writes. Keep that split or one will overwrite the other.

Migrations chain: unknown or v1 goes through `migrateToV2` (also imports the legacy `pomorpg_*` keys and deletes them), then `v2ToV3` drops the skill tree fields. `loadSave` writes the migrated result back.

Writes go through `trySetItem` so a full or blocked `localStorage` does not throw.

## Timer

`useTimer(duration)` counts down to a real end timestamp (`Date.now() + seconds * 1000`) and recomputes remaining time each second. A backgrounded tab or a sleeping machine corrects itself on the next tick. Pause keeps `secondsLeft`, start sets a new end time from it.

Two instances: focus, and a break timer that only hardcore uses.

Completion is detected by the effect above, not by the hook.

## Alerts

`unlockAudio()` creates or resumes the `AudioContext`, and has to run inside a click or change handler (autoplay policy). It runs on the alerts checkbox and on Start Focus Session. `playChime()` is three square wave beeps. The OS notification only shows when permission is granted and the tab is hidden.

The title flash in `App.tsx` is a separate effect.

## Styling

Theme is CSS variables in `index.css`, dark by default, light via `data-theme="light"` on `<html>`. `App.css` has layout and components. Single column, `min(740px, 92vw)` panel, flex rows that wrap, so it holds up on narrow screens.

## Rough edges

Tracked in README (Known Issues and Roadmap) or as `todo` comments in the code:

- todo: `App.tsx` does everything, split into screen components
- todo: constants (`FOCUS_DURATION`, `HARDCORE_BREAK_DURATION`, `CLEAN_BONUS_XP`, boss interval) belong in one config file
- todo: `sessionStorage.ts` is a misleading name, it is not the browser's `sessionStorage`
- `loadSave` writes on every read, and `App` reads the save on every render for streaks and boss progress
- Reset Data clears storage in two places (`resetSave`, `resetPomoRpgStorage`)
- CI builds only, no lint, no tests

## Where changes plug in

| Change | Touch |
|---|---|
| New upgrade type | `upgrades.ts` (type and options), `App.applyUpgrade` |
| New boss | `bosses.ts` list |
| New persisted field | `SaveDataV3` and `defaultSaveV3` in `storage.ts`. Changing the shape needs a V4 and a migration |
| New reward or rule | the completion effect in `App.tsx`, numbers in `game/` |
| Configurable durations | replace the constants in `App.tsx`, store in the save |
| New screen | add a `mode` value and a `case` in the render switch |
