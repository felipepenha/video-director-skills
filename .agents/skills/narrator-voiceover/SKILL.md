---
name: narrator-voiceover
description: Generate TTS voiceovers with Kokoro for videos, including voice selection, speed/cadence tuning, pronunciation overrides, subtitle syncing, and Portuguese (PT-BR) phonetic rules.
---

# Narrator Voiceover (Kokoro TTS)

Use this skill when generating TTS voiceovers (`voiceover.mp3` and `timestamps.json`) from `narration.txt` using Kokoro TTS, either standalone or when invoked by `manim-skill` during **Phase 2: TTS**.

## Narration Format

`narration.txt` uses a YAML-like list of spoken lines. Each entry becomes one TTS clip:

```
subtitles:
- First voiceover line.
- Second voiceover line.
- Each entry becomes one TTS clip.
```

## Generating TTS

The Kokoro Python environment (`pyproject.toml`) and `tts-generate.py` currently live in `.agents/skills/manim-skill`:
- `MANIM_SKILL_DIR` = `.agents/skills/manim-skill` (resolve to its absolute path)
- `TOOLS_DIR` = `<MANIM_SKILL_DIR>/tools`

Run `tts-generate.py` from `SESSION_DIR` (or the directory containing `narration.txt` when used standalone; unchanged lines are served from `.tts-cache/`). Run `uv sync --project "$MANIM_SKILL_DIR"` first if dependencies are not yet installed:

```bash
KOKORO_SPEED=1.22 uv run --project "$MANIM_SKILL_DIR" python "$TOOLS_DIR/tts-generate.py" --narration narration.txt
```

- **Default Voice**: `am_michael` (Michael, male American English). Use `--voice <name>` (e.g., `af_heart`, `am_adam`, `bf_emma`, or `pm_alex` / `pf_dora` for Portuguese — browse all voices at https://rewind.ai/voices/) to select another voice.
- **Voice Cadence & Speed (~92 BPM)**: `tts-generate.py` reads `os.environ.get("KOKORO_SPEED", "1")`. Kokoro speaks ≈2.5 words/second at default speed (`KOKORO_SPEED=1.0`). Setting `KOKORO_SPEED=1.22` accelerates voice cadence to approximately 92 BPM (~3.0 to 3.2 words/second), producing a brisk, engaging explainer rhythm without pitch or formant distortion.
- **Outputs**: Produces `voiceover.mp3` and `timestamps.json`. The run prints how many clips it found — confirm it matches your narration line count (a mismatch means the block didn't parse; fix the format in `narration.txt`).
- **Timing Budget**: Read `timestamps.json` before writing animation code — each `duration_s` is the exact time budget for that subtitle's segment.

## Pronunciation & Phrasing Controls

- **Prosodic Pauses**: Insert commas after proper nouns or clause boundaries (for example, `Programming,`, `Takehi,`) to introduce natural ~0.2s breath pauses.
- **English IPA Phonetic Overrides**: For English voices, Kokoro supports inline markdown-style phoneme links `[Word](/ipa/)` (for example, `[Takehi](/tɑːˈkeɪhi/)`). `tts-generate.py` sends the IPA phonemes directly to Kokoro while automatically stripping the bracketed link in `timestamps.json` so on-screen subtitles display clean text.

## Portuguese (`pt-br`) Voiceover

Use these rules when generating Portuguese (`pt-br`) narration (invoked by `narrator-script` or `manim-skill`):

### Voice & Speed
Run `tts-generate.py` with a Portuguese (`pt-br`) voice — e.g., `pm_alex` (male) or `pf_dora` (female) — and `KOKORO_SPEED=1.22`:

```bash
KOKORO_SPEED=1.22 uv run --project "$MANIM_SKILL_DIR" python "$TOOLS_DIR/tts-generate.py" --narration narration.txt --voice pm_alex
```

### Pronunciation Rules for Abbreviations & English Terms
**Never use `[Word](/ipa/)` IPA overrides** with Portuguese Kokoro voices — the Portuguese G2P/tokenizer can misread IPA symbols and pronounce garbage characters.

Instead, write **plain Portuguese phonetic spellings** directly in `narration.txt`, while keeping the proper technical spelling in on-screen `Tex(...)` / `MathTex(...)` objects in `script.py`.

The table below shows **examples only** — always use your best judgment to identify any new English technical terms, acronyms, or model/library names in your script and adapt them phonetically into Portuguese:

| Technical Term / Abbreviation | Write in `narration.txt` |
|---|---|
| `LLMs` | `éle éle emes` |
| `LayerNorm` | `Lêier Norm` |
| `ModernBERT` | `Módern Bért` |
| `GELU` | `Gêlu` |
| `noul` | `nôul` |
| `softmax` | `sóftmax` |
| `backbone` | `bék-bone` |
| `logit` / `logits` | `lógit` / `lógits` |

## Syncing Subtitles

After any edit to `narration.txt`:
1. Re-run `tts-generate.py` (unchanged lines are served from `.tts-cache/`).
2. Read the updated `duration_s` and `text` from `timestamps.json`.
3. Update `dur` and `self.add_subcaption(...)` in `script.py` to match `timestamps.json` exactly.
4. Run `lint-subtitles.py script.py` before rendering.
