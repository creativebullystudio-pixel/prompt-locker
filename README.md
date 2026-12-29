# Prompt Locker

AI doesn't understand art direction. It only understands adjectives.

**Prompt Locker** (`v0.1.0-public-test`) is a text-only creative direction and prompt-locking skill for AI image and video workflows. It replaces vague buzzwords (`photorealistic`, `cinematic`, `stunning`, `luxury`, `flawless`) with concrete lighting physics, camera viewpoints, surface wear, reference-locking rules, and a negative-to-positive anti-pattern library.

By default, Prompt Locker never generates media inside your chat. It guides you through quick art-direction decisions and outputs a clean, standalone `LOCKED PROMPT` block ready to paste into Google Flow or your preferred image/video generator.

## How It Works (5 Steps)

1. **Drop your brief, idea, or reference.** Start with a rough concept, an uploaded product/character photo (`@img1`, `@img2`), a pasted prompt to audit, or a failed generation to fix.
2. **Answer a short multiple-choice triage.** Reply with compact picks like `1A, 2C, 3B` (or say `you choose` for Fast Lock) so every major visual decision is made before writing a single prompt line.
3. **Lock invariants and physics.** Prompt Locker separates what must never drift (product geometry, logos, typography, identity, palette) from scene variables, then translates mood words into concrete light sources, shadows, lens behavior, and material imperfections.
4. **Copy the standalone `LOCKED PROMPT`.** Paste the fenced `text` block directly into Google Flow or your chosen image/video model. Every prompt works on its own with no "same as above" shortcuts or unfilled placeholders.
5. **Iterate one variable at a time.** Inspect the real output, then use **Edit Lock** (change one detail in an existing image) or **Fix Mode** (diagnose a failed output and adjust a single variable) so framing and identity do not drift.

## What's Inside `SKILL.md`

- **The 5 Core Laws:** Decision Before Generation, Hero Decision Rule (1 hero, max 2 supporting, 5-word test), Fidelity and Anchors, Physics Not Adjectives, and Camera Is a Character.
- **Style Systems:** Bazaar Editorial, Product Campaign Candid, Hybrid, Ritts Sculptural, Raw Skin (Zero Diffusion), Studio Lens Hero (8-10mm rectilinear), Illustration / Vox Graphic, Custom Photographer Study, Design / Layers / SVG, and Video Anti-Float Laws.
- **Proof Lock & Commercial Evidence:** Prevents fabricated testimonials, fake ratings, or unverified claims in ads, carousels, and landing visuals.
- **Workflow Routes:** Create, Idea-First, Edit Lock, Fix Mode, Audit & Upgrade, Assess Reference, Photographer Study, Carousel Series, Video, Proof Only, and Learn/Patch.
- **Anti-Pattern Library (Appendix D):** Converts fragile negative prompts (`no plastic skin`, `no CGI lighting`) into positive physical realities.

## Setup & Triggering by Model

Copy the contents of [`SKILL.md`](./SKILL.md) into your preferred tool.

### Gemini (Skills vs. Gems)
- **Gemini Skills (triggered):** Add `SKILL.md` as a Gemini skill and invoke it directly in chat with `@prompt-locker` (or a slash route like `/prompt-locker idea`, `/prompt-locker product`, `/prompt-locker audit`).
- **Gemini Gems (automatic):** Create a new Gem, paste the full contents of `SKILL.md` into the **Instructions** field, and save. Every chat in that Gem runs Prompt Locker automatically without needing `@prompt-locker`.

### Claude (Projects & Claude Code)
- **Claude Projects (automatic):** Create a Claude Project and paste `SKILL.md` into **Project Instructions** (or attach it to Project Knowledge with an instruction to follow `SKILL.md` for all image/video prompting).
- **Claude Code:** Place `SKILL.md` in `.claude/skills/prompt-locker/SKILL.md` (project-level) or `~/.claude/skills/prompt-locker/SKILL.md` (global) and invoke with `@prompt-locker` or `/prompt-locker`.

### ChatGPT (Custom GPTs & Projects)
- **Custom GPTs (automatic):** Create a GPT, paste `SKILL.md` into the **Instructions** box (or upload `SKILL.md` under Knowledge and instruct the GPT to follow it strictly), and turn off Image Generation if you want hard text-only enforcement.
- **ChatGPT Projects (automatic):** Add `SKILL.md` to Project Instructions or Project Files so every thread in the project uses the locker automatically.

### LM Studio / Ollama (Local LLMs)
- **LM Studio (automatic):** Open your model's **System Prompt** panel and paste the full `SKILL.md`. Use a model with a large context window (32k+ recommended) so the full spec stays active across multi-turn sessions.
- **Ollama (automatic):** Create a `Modelfile` that embeds `SKILL.md` inside a `SYSTEM """ ... """` block, then build and run your custom local Prompt Locker model (`ollama create prompt-locker -f Modelfile`).

### Antigravity
- Place `SKILL.md` in your workspace or global skills directory (for example, `skills/prompt-locker/SKILL.md`).
- Trigger it in chat with `@prompt-locker` or start describing a visual brief, prompt audit, or reference photo.

## Quick Test Prompts

Try either of these right after loading `SKILL.md`:

### Test 1: Idea-First Product Shot
```text
@prompt-locker I want a candid 4:5 shot of a matte ceramic coffee dripper on a slightly messy kitchen counter right after a morning pour-over. Real steam, a damp coffee ring on the wood, harsh window sunlight from the left, no studio polish.
```

### Test 2: Audit & Upgrade a Weak Prompt
```text
@prompt-locker audit this prompt:
Create an ultra-realistic 8K cinematic luxury photoshoot of a woman holding a perfume bottle, stunning lighting, flawless skin, masterpiece, best quality --ar 4:5 --v 6
```

## Examples

Prompt Locker was used to direct all 14 example outputs in [`examples/EXAMPLES.md`](./examples/EXAMPLES.md), covering multi-slide brand continuity (`CALME`), zero-diffusion Raw Skin portraits, candid outdoor product campaigns, practical nighttime lighting, and typography-integrated aftermath scenes.

| CALME Brand Continuity | Raw Skin (Zero Diffusion) | Hard-Sun Product Campaign |
| :---: | :---: | :---: |
| ![CALME brand flatlay](./examples/calme-03-brand-flatlay.png) | ![Raw skin close-up](./examples/raw-skin-close-up.jpg) | ![Patio set in hard midday sun](./examples/product-patio-hard-sun.jpg) |

See the full gallery and art-direction breakdown in [`examples/EXAMPLES.md`](./examples/EXAMPLES.md).

## Help Test It

This is the initial public test release (`v0.1.0-public-test`). If you test Prompt Locker across different LLMs or image/video generators, please open a **GitHub Issue** with:

- **Model & generator pair** (for example, Claude + Google Flow, Gemini Gem + Imagen, Ollama Qwen + Flux).
- **What broke or drifted** (ignored rules, leaked placeholders, accidental image generation, or weak physics translation).
- **Before/after examples** or ideas for new style systems and anti-patterns.

## License

MIT License. See [`LICENSE`](./LICENSE) for details.
