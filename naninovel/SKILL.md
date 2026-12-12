---
name: naninovel
description: Implement and verify EndGods Naninovel scripts and integration. Use when changing .nani syntax, Commands, variables, localization, actors, audio or backgrounds, import, narrative UI, or gameplay handoff.
---

# Naninovel Integration

Use the installed package manifest, source, project Commands and specifications for version-sensitive behavior. Check `Packages/com.elringus.naninovel/package.json` before relying on versioned examples.

## Scope Boundary

- `naninovel` owns `.nani` syntax, engine Commands, custom Command implementation, variables, managed text, narrative UI, actors, audio commands, and script import.
- `vn-game-systems` owns map/town/dungeon/inventory/time state, node progression, continue-game landing, and gameplay flow.
- When both apply, gameplay state stays in C# systems; the script presents one event and invokes explicit project Commands. Script completion returns control to the owning system.

## Authority Router

Follow `AGENTS.md`. Use `Docs/INDEX.md` when the owner is unclear. Select only the affected topics below.

- project overview and configuration: `Docs/Knowledge/naninovel.md`
- custom Command aliases and contracts: `Docs/systemspec/story_commands.md` and `Assets/Game/Scripts/Story/Commands/`
- script import and baking: `Docs/Knowledge/naninovel_script_management.md`
- backgrounds: `Docs/rules/rules_nani_bg.md`
- audio/BGM ownership: `Docs/design/audio.md`
- narrative UI sorting: `Docs/rules/rules_uilayer.md`
- Text Animator tags: `Docs/Knowledge/textanimator.md`
- map bridge behavior: `Docs/systemspec/map_system.md`
- exact built-in parameters: `Packages/com.elringus.naninovel/Runtime/Commands/`

## Select the actual boundary

- For dialogue, choices, labels, track control, text effects, map events or media, use [script and handoff rules](rules/scripting-best-practices.md). Prefer ordinary generic dialogue. In 1.21, `@choice` waits at the end of a chain. `@addChoice` only registers. A track stop alone cannot prove story completion.
- For a C# command or alias, compare [command contracts](rules/custom-commands.md) with the current implementation. Preserve the engine signature and project CommandServices.
- For persistence, replay, rewards or progression, use [variables and state](rules/state-variables.md). Keep game saves under their existing owner.
- For localization or actor motion, use [Managed Text](rules/managed-text.md) or [actor animation](rules/character-animation.md) respectively.

Use the current package and project contract if an example has drifted. Reimport affected scripts after edits. Broad parser, path or parameter changes need all affected imports and a fresh Console check.

## Verification

- `.nani` content: reimport, clean parse Console, and play the affected narrative state.
- Custom Command C#: update `Docs/systemspec/story_commands.md` when behavior changes, run project lint, Unity recompile, Console check, and the smallest focused test/flow.
- Variable or progression change: new game/default values, repeat entry, save/load round trip, and invalid/legacy state where relevant.
- UI/actor/background/audio change: verify the real player-visible state; include a screenshot when the visual screen changes.

Report the package/API source checked, scripts or Commands changed, import result, Console state, gameplay/save implications, and focused flow evidence.
