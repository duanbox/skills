# SFX CLI

For ACE-Step ambience, use the maintained script instead of rebuilding its graph:

```powershell
Tools/venv/Scripts/python.exe Tools/audio/sfx_generator.py --list
Tools/venv/Scripts/python.exe Tools/audio/sfx_generator.py --id SFX_ID
```

Use `--all` only for an explicitly requested batch. For recording installation or transient generation, inspect the selected script's current `--help` and project documentation before execution; do not guess flags.

Keep raw candidates under `ai/Audio/SFX/`. Promote only selected, processed outputs to `Assets/Game/Audio/SFX/`.
