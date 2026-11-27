---
name: narrator-script
description: Write and iteratively revise video narration scripts with mandatory user approval at every round. Invokes narrator-voiceover when writing in Portuguese or configuring TTS, and is invoked by manim-skill during Phase 1 (Narration).
---

# Video Script Writer

Use this skill whenever writing or revising a video narration script — either standalone or when invoked by `manim-skill` during **Phase 1: Narration**.

## Core Rules

1. **Mandatory User Approval Every Round**:
   - After writing a new script or revising an existing one, **always present the full script to the user and explicitly ask for approval** before proceeding to TTS, rendering, or any downstream step.
   - Never skip approval, even for minor edits or revisions. If the user requests changes, revise the script and ask for approval again.
2. **Portuguese Narration**:
   - When requested to write in Portuguese (`pt-br`), **invoke `.agents/skills/narrator-voiceover/SKILL.md`** (`narrator-voiceover`) and follow its **Portuguese (`pt-br`) Voiceover** section for pronunciation, phonetic spelling, and voice rules.
3. **Spoken Lines Only**:
   - Write only the spoken narration lines. Do not include stage directions, camera cues, or visual descriptions inside the spoken lines.

## Format (for `manim-skill` / Kokoro TTS)

When writing `narration.txt` for `manim-skill`, use the exact YAML-like list format below (each entry becomes one TTS clip):

```
subtitles:
- First voiceover line.
- Second voiceover line.
- Each entry becomes one TTS clip.
```

## Pacing & Phrasing

- **Target pacing**: Kokoro speaks ≈2.5 words/second at default speed (`KOKORO_SPEED=1.0`), or ≈3.1 words/second at `KOKORO_SPEED=1.22` (~92 BPM explainer cadence). Size lines to match the target video length.
- **Prosodic pauses**: Insert commas after proper nouns or clause boundaries (e.g., `Programming,`, `Takehi,`) to introduce natural ~0.2s breath pauses.
- **Pronunciation**:
  - For **English**: Kokoro supports inline IPA overrides `[Word](/ipa/)` (e.g., `[Takehi](/tɑːˈkeɪhi/)`).
  - For **Portuguese**: Never use `[Word](/ipa/)`; follow the `narrator-voiceover` skill's Portuguese phonetic spelling rules instead.

## Workflow

1. **Draft or Revise**: Write the script (or apply requested revisions to the existing script/file such as `narration.txt`).
2. **Review**: Present the script clearly to the user and ask for explicit approval (or further edits).
3. **Iterate**: Repeat steps 1–2 until the user approves.
4. **Handoff**: Once approved, return control to the caller (e.g., `manim-skill` Phase 2: TTS).
