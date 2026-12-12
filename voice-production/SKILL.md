---
name: voice-production
description: Create, review, and locally revise EndGods Chinese character dialogue audio while preserving saved voices and stable dialogue IDs. Use for new spoken lines, wrong delivery or pronunciation, voice auditions, and approved replacement takes; not BGM, SFX, or live voice chat.
---

# Character Voice Production

Use the current checkout and actual batch. In `Docs/design/voice.md`, select the relevant review, generation or integration guidance (§0 and §§7.10–7.13). Consult §§7.15–7.16 for IndexTTS 2.5 or CosyVoice 3. Consult CLI help when running a command. Keep model-specific commands in the project document.

## Turn feedback into a bounded task

Accept ordinary language, for example: `羲和：“别急，天还没塌。”现在像在喊口号，希望是轻松安慰铜铃，带一点笑意。`

- Locate the exact character, script, stable line ID, source text, current take, and one or two surrounding exchanges. Ask only when the line or intended meaning remains ambiguous; users need not supply internal IDs.
- Distinguish mispronunciation/missing words, timing/stress, emotional delivery, character identity, and playback/mixing faults. A playback fault needs diagnosis, not a new voice design.
- Record a short performance direction: who is speaking to whom, intention, emotional intensity, pace, stresses/pauses, and what sounded wrong. This is a review brief, not proof the backend accepts those parameters.
- Preserve fixed reference WAVs, transcripts, versions and provenance. XiHe is male; teasing names such as “羲和姐” do not change his identity. Do not redesign a character because one delivery is wrong.

For generation or directed repair, consult [voice routes](references/voice-routes.md) for the selected backend, fixed reference and audition constraints.

## Review and select

Review the original audio directly when supported. Use signal or ASR checks for truncation, silence, clipping and word accuracy when relevant or required by the batch contract. ASR scores do not prove correct delivery or voice identity. Do not report subjective listening as completed unless it occurred.

Provide the original and clearly labeled candidates, with the source line and intended change. Compare ordinary conversation first; do not make every mythic character declaim, whisper, or sound reverberant. Human judgment covers identity, emotion, implied meaning and continuity with neighboring lines.

When the user asks to choose among takes, retain candidates until that choice. If the user has already authorized agent selection and game integration, select within that authorization and continue, preserving any outstanding human-review status. Do not introduce a repeated approval gate. Existing Demo-use authorization is not final casting approval.

## Integrate only the chosen change

For Qwen, restore the chosen seed and use the original batch's cache to refresh the report (§7.13). For Index/Cosy, use `select-audition --candidate <candidate.json> --review-note <reason>`, then `collect` (§7.16). Selection is persisted per stable line ID in `voice_selections.json`, with prior choices retained. Never hand-edit a report to impersonate Qwen output. Source/ref/request/result/ASR/WAV validation is required again at selection and collection; do not carry old repairs/exceptions onto a new take. Calibration and document-only candidates are not promotable game lines.

Before `promote-demo --replace-owned --dry-run`, confirm source text, reference version and actual selected WAV still match the decision. A one-line repair normally means one replacement and all other files kept; an identical candidate can mean zero replacements. Preserve the actual per-line backend, parameters, reference and model-license record in promotion provenance. Index uses its bilibili Model Use License, not Qwen/Cosy's Apache label. Model licensing does not authorize an unlicensed speaker reference.

Keep the existing `.meta` / GUID and owned-resource rollback history. Respect ownership/hash conflicts. Do not suppress QA or reuse stale repair evidence. After actual audio replacement, verify the affected line and its immediate transition in the existing Unity Editor through the verified CLI/MCP route; use a standalone Player only for a concrete Editor evidence gap.

Report separately: generated, technically checked, human-listened/selected, integrated, and game-playback verified. Close with `Verified`, `Should work`, or `Skipped / blocked` and the exact remaining limitation. An accepted preview alone is not verified game playback.
