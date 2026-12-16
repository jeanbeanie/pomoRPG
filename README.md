# PomoRPG

> Have you done your part in the war against procrastination?

## Overview

PomoRPG is a gamified pomodoro productivity tool inspired by Role Playing Games (RPGs). Start a timer dedicated to completing tasks without distraction. When the session ends, your loyal adventurer's expedition is tallied up: monsters defeated, XP earned, and a boss fight every few sessions. Staying focused rewards you with experience points (XP).

[Play the live site here!](https://jeanbeanie.github.io/pomoRPG/)

**Current Version:** 0.7.0

## Features

- **Pomodoro Timer**: 25 minute focus sessions with start, pause and reset, plus an optional auto-start for the next session
- **XP System**: Earn 10 XP for each completed session
- **Adventurer**: A character with a level, attack and speed. Each session earns character XP, and you pick an upgrade at every break
- **Adventure System**: When a session ends, your adventurer's run is worked out from the session length and their attack: enemies defeated, gold and character XP
- **Boss Battles**: Every 4 completed sessions your adventurer faces a random boss. The result is a win or a loss based on attack, shown in the break summary and recorded in the adventure log. There are no boss rewards yet
- **Streak Tracking**: Daily streak and best streak shown on the home screen
- **Adventure Log**: The latest entry on the home screen, expandable to the last 10. The most recent 200 are kept
- **Alerts**: Optional chime and OS notification when a session ends
- **Dark Mode**: Toggle on the home screen
- **Installable**: Works as a PWA, with your save kept in the browser

## How to Use

1. **Name Your Quest**: Type what you are working on. It is optional, a blank name is saved as "Untitled"
2. **Start Your Timer**: Start a 25 minute focus session and work without distractions
3. **Adventure Unfolds**: Your adventurer is out exploring while you stay focused
4. **Earn Rewards**: When the timer ends you earn XP, see how the run went and get a new entry in your adventure log
5. **Pick an Upgrade**: Choose an upgrade during the break, then continue
6. **Face Bosses**: Every 4th session ends with a boss fight. For now it is a win or a loss, with no bonus
7. **Build Momentum**: Repeat to develop consistency and focus over time

### Hardcore Mode

Enable hardcore mode on the home screen for an extra challenge:
- The break is a locked 5 minute timer. Continue is disabled and the break ends on its own at zero. Normal breaks have no timer
- Pausing, resetting or ending the focus timer marks the run as not clean. Pausing is not blocked
- A clean run earns +10 XP and a note in that session's adventure log entry

## Development

```bash
npm install
npm run dev      # dev server
npm run build    # type check and production build
npm run lint
npm run preview  # preview a production build
```

Pushes to `main` are built and deployed to GitHub Pages.

## Status

Essential features are functional. The core loop is ready to help build consistency and focus, with many enhancements planned.

## Roadmap

- [ ] Enhanced adventure log with richer flavor text
- [ ] Project suggestions based on work history
- [ ] Boss rewards and specialized bonuses
- [ ] Weekly milestone bonuses for long-term goal progression
- [ ] Full hardcore mode implementation, including disabling pause
- [ ] Clean run achievement system with tiered rewards
- [ ] Visual polish: animations and more sound effects
- [ ] Rebuild the skill tree from scratch
- [ ] Automated tests and a lint step in CI
- [ ] Break up App.tsx into smaller screen components
- [ ] Customizable focus and break durations
- [ ] Show the adventure unfolding during a focus session, not only after it ends

## Known Issues

- [ ] Tab title flash on session end likely stops almost immediately
- [ ] `accountXpBoost` upgrade has no effect
- [ ] Skipping the upgrade choice applies the attack upgrade automatically
- [ ] Gold is earned but never saved or spent
- [ ] Boss fights give no rewards (the Features list claims bonus XP)
- [ ] Normal breaks have no break timer, only hardcore breaks do
- [ ] `loadSave` writes to localStorage on every read, and `getBossProgress` calls it on every render
- [ ] Reset Data clears storage twice (`resetSave` and `resetPomoRpgStorage` overlap)

---

**Remember:** Every pomodoro cycle completed is a win.
