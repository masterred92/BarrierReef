# Changelog

## 1.0.4
- Supports WoW: Forever 1.60.1 and 1.60.2.

## 1.0.3
- FrostSuite library r7: on WoW: Forever, where the client reports no realm name, the "Hide until I learn" choice is now saved per character name. Choices saved before Nov 19 are asked once more, and characters with the same name on different realms share the choice.
- KennyShared 2.0.1: settings load safely after going back to an older version of the addon; saved data from a newer version no longer causes a Lua error on login.

## 1.0.2

- Keep tracking Ice Barrier during previews and avoid declaring the shield down or cooldown ready from unreadable aura and cast observations.

## 1.0.1 (Nov 20, 2026)

- Layout fixes (FrostSuite-1.0 r4, shared by the suite): a status too long to sit beside the title moves to its own line instead of running into it, and box heights fit their text.
- Box is 78 px in combat, so the `REFRESH` line sits inside it.
- Low-level Mages (FrostSuite-1.0 r6, shared by the suite): until you have the Ice Barrier talent the box shows one calm line, e.g. `Take Ice Barrier at level 40`, with a small **Hide until I learn** button (saved per character). It steps aside in combat and comes back by itself as soon as you learn it (checked when you learn a spell, level up, change talents or leave combat).

## 1.0.0 (Nov 20, 2026)

First release, part of the Frost Suite.

- Shows Ice Barrier's damage window: `REEF +20%`, `BUFF +15%` with `REFRESH`, or `SHIELD DOWN` in combat when it's off cooldown.
- The +15% minute comes from the Frigid Power buff when the game lets addons read it, otherwise from your cast plus 60 seconds.
- The shield is read from the Ice Barrier buff only when the game allows it. Otherwise the box says `shield state unknown`
  and never shows +20%.
- 30-second cooldown from your cast; Cold Snap clears it. One pulse and the game's Frost Armor sound when the shield goes down.
- `/frost reef test | sound on|off | debug`. Docks with the other Frost Suite boxes.
