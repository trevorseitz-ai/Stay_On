# Stay On: game breakdown

Dec 11, 2026 · @Trevor Seitz

## Overview and core rule

Stay On is an endless night-driving game for one thumb. A red car drives itself up a winding neon road, and the player only controls which way it steers. The aim is to go as far as possible without leaving the road.

- **Hold = steer left. Release = steer right.** There is no "go straight." The car always drifts one way or the other, so the player steers by tapping in a rhythm.
- **Touching an edge line ends the run.** The car is 34 px wide, and the run ends as soon as its body touches either glowing edge. There are no lives, shields or continues.
- **Score is distance in metres.** The car speeds up on its own, so the only skill is steering.

Source: `Stay_On_iOS/mobile/src/App.tsx`.

## Steering feel

Steering is weighty but quick to reverse, and the two directions are deliberately unequal.

- **Easing:** steering eases toward its target direction rather than snapping to it.
- **Quick reversal:** pressing or releasing while moving the other way gives an immediate push of 72% of full strength.
- **Gentle start:** steering is softer for the first 20 m (110 instead of 145 px/s), so the opening is forgiving.
- **Lopsided drift:** releasing steers harder than holding. From Level 6, the rightward drift gets 5% stronger every 5 levels.
- **Touch anywhere:** the "PLACE THUMB HERE" wheel at the bottom is only a guide. A press anywhere on the screen steers.

## How it gets harder

A new difficulty level starts every 300 m in iOS 1.0.2. On Easy, the first transition flashes **FASTER** at 300 m. A 500 m target can be used as a score challenge; it is not a level transition.

| Level | What changes | Message on screen |
| --- | --- | --- |
| 2 | Faster | FASTER |
| 3 | Road narrows | ROAD NARROWER |
| 4 and up | Faster and narrower until their caps | FASTER • NARROWER |
| 10 and up | Extra turns added | (no message) |

- **Speed:** starts at about 20 m/s. It rises with distance and gets a bump at each level, up to a cap of about 42 m/s.
- **Road width:** about 56% of the screen width to start, losing 14 px per level down to a minimum of 118 px. On a typical phone, width and speed both stop changing around Level 10 to 11.
- **Extra turns:** after that, the game keeps getting harder by adding tighter turns. These start at Level 10 and reach full strength around Level 18. They are limited so the road never goes off the screen.
- **Same track every run:** the road's shape comes from a fixed formula, not random numbers. A given screen size always gets the same course, so players can learn it by heart.

## Difficulty modes

Difficulty only sets the starting level; the rules above apply from there. The player picks it on the menu, and the choice is saved.

| Mode | Starting level | What the player faces at the start |
| --- | --- | --- |
| Easy | 1 | Full-width road, base speed |
| Medium | 5 | Already faster and narrower |
| Hard | 10 | Speed and width near their limits; extra turns begin right away |

## Flow of a run

A run goes menu → countdown → driving → crash, then back to driving or the menu.

1. **Menu:** STAY ON title, a Top 5 list (distance and difficulty), a Total Drives count, the difficulty choice, a START button and "HOLD = LEFT / RELEASE = RIGHT."
2. **Countdown:** about 1.2 seconds with "GET YOUR THUMB READY," then a "GO" flash.
3. **Driving:** the top of the screen shows distance, the best distance so far and the current level.
4. **Crash:** the screen shakes, a crash sound plays (generated in code, no audio file), and "CRASHED" appears with the distance and the level reached. A flashing NEW HIGH SCORE banner appears when the best is beaten.
5. **After the crash:** GO AGAIN, BACK TO MENU, QUICK FEEDBACK and, on iOS without the paid unlock, REMOVE ADS with a Restore purchase link.

## Other features

Everything is stored on the device; there is no account and no online leaderboard.

- **Saved on the device:** best distance, Top 5, total drives, difficulty choice and mute setting.
- **Music:** "Neon Drift Circuit" plays on a loop, with a mute button that remembers its setting.
- **Look:** a dark road with yellow-green glowing edges, a dashed centre line, a red car that tilts as it steers, and made-up neon billboards along the road ("NEON MOTEL", "TURBO TIRES", "MILE 8 DINER" and others).
- **Feedback form:** after a crash, a short form asks "What made you stop?" with five choices and an optional note.

## Money and analytics

The iOS app earns from ads and a one-time Remove Ads purchase. The browser version (`Stay_On_iOS/source/`) is the same game with no ads and no purchases.

- **Ads (iOS):** eligible free players can see a top banner. The game attempts a full-screen ad after every second counted crash, only if one is ready. The crash counter persists across launches.
- **Remove Ads:** a one-time purchase through RevenueCat that turns off both kinds of ad, with a Restore purchase option.
- **PostHog events:** runs started and ended (distance, level, difficulty, new best), difficulty changes, mute changes, feedback, and purchase and restore results.

## Open issues

- [x] **The feedback note was discarded.** Fixed: the iOS app now sends the cleaned note (and the run distance) with the `feedback_submitted` event.
- [ ] **Medium and Hard start harder than their level number suggests.** Hard starts at near-minimum road width with the extra turns already active. This is intended, but worth a playtest to confirm it feels right.
