---
name: portuguese-voiceover
description: Best practices for generating Portuguese (PT-BR) TTS voiceovers with Kokoro for Manim videos, including phonetic spelling rules for English technical terms and abbreviations.
---

# Portuguese Voiceover (Kokoro TTS)

Use this skill when generating Portuguese (`pt-br`) narration for videos with `video-script` (`.agents/skills/video-script/SKILL.md`), `manim-skill` (`.agents/skills/manim-skill/SKILL.md`), and Kokoro TTS.

## Voice & Speed

Run `tts-generate.py` with a Portuguese voice (e.g., `pm_alex` or `pf_dora`) and `KOKORO_SPEED=1.22`:

```bash
KOKORO_SPEED=1.22 uv run --project "$SKILL_DIR" python "$TOOLS_DIR/tts-generate.py" --narration narration.txt --voice pm_alex
```

## Pronunciation Rules for Abbreviations & English Terms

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
