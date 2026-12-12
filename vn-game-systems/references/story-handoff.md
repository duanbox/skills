# Map and story handoff

1. A map/town/dungeon event script describes the event at that location.
2. Script completion returns control to the owning gameplay system.
3. Region and node progression is driven by system state and project Commands, not a long chain of cross-region `@goto` calls.
4. Entry scripts initialize or present the current location; they do not secretly orchestrate the whole mainline.
5. Changes to story-triggered state must be checked for repeat entry, one-time rewards, save/load, and continue-game behavior.
6. For multi-day, demo, mainline, or playable-closure work, keep a route ledger before implementation:
   `DaySlot / entry point / ActionType / output flag or Quest / save checkpoint / Continue expectation / player-visible signal / minimum verification`.
   Start at the first failing checkpoint. Recheck each repair and continue through the authorized route until complete or blocked. Respect explicit single-row requests.
7. Time-advancing POIs are one contract, not separate UI and time tasks. Define the available-time marker, blocked-time Toast, completed-state priority, repeat-click behavior, single input dispatch path, success checkpoint, and Continue restore expectation together.
