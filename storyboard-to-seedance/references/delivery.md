# Manifest and video QA

For every generated take, create or update the project manifest or same-name JSON sidecar with generation entry, model ID, request/job ID, exact shot prompt, reference paths, editorial target duration, requested and actual generation duration/resolution, aspect ratio, audio presence, raw output path, selection status, and QA result.

Before selection or Unity delivery:

- run `ffprobe` on the actual MP4 for codec, dimensions, frame rate, duration, aspect ratio, audio stream, and size;
- When the current tool can inspect the original video, review the full sequence for identity, composition, props, text, flicker, motion and handoff continuity.
- Extract frames and build a contact sheet when the delivery contract requires it (including Grok raw takes under Docs/rules/rules_video.md), direct inspection is unavailable or frame comparisons are needed. Report unverified motion or audio explicitly.
- for character highlight takes, verify decisive-action timing, cause-and-effect readability, exact object or enemy counts, costume and safety constraints, and whether the final frame fully resolves the stated result;
- for combat cut-ins, verify that enemy count, threat distance, player posture, and final-frame state can hand directly into the actual combat command without implying escape, victory, or an extra dialogue beat;
- move only selected takes through `04_selected`, `05_post`, and `06_final`;
- promote to `Assets/Game/Art/Video/` only after the video rules' encoding, naming, final-frame, Naninovel/Inspector, and QA gates pass.

Report the board path, nine-shot QA, prompts, manifest path, raw/selected take paths, `ffprobe` evidence, review method, any required contact sheet, and every skipped or blocked gate.
