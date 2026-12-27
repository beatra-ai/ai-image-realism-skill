# AI Image Realism Skill

English | [简体中文](./README.zh-CN.md) | [日本語](./README.ja.md)

> 👉 See also [AI Image Generator Skill](https://github.com/beatra-ai/ai-image-generator-skill)

Make existing AI portraits, product images, and marketing visuals look more natural by fixing plastic skin, malformed hands and faces, repeated textures, and inconsistent lighting, from inside Claude Code, Cursor, Codex, Windsurf, Cline, or OpenClaw.

> [!IMPORTANT]
> Rendering needs a [Beatra](https://beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=ai-image-realism-skill) account and uses credits. The skill itself is free to install.

| Question | Answer |
| --- | --- |
| **What it does** | Make existing AI portraits, product images, and marketing visuals look more natural by fixing plastic skin, malformed hands and faces, repeated textures, and inconsistent lighting. |
| **Models** | Qwen Image 3.0, Qwen Image 2.0 Fast, MiniMax H3 Image, Qwen Image 3.0 Pro, Wan Image 2.7 Fast, Qwen Image 2.0 Pro, Wan Image 2.7 Pro, Gemini Nano Banana 3, GPT Image 2.5 Flare, GPT Image 2.5 Sunburst, GPT Image 2 |
| **Requirements** | Python 3.10+ and an agent that loads `SKILL.md` |
| **Cost** | Free to install. New Beatra accounts include 600 starter credits (no card required, non-expiring). One-time purchases with no auto-renewal: Starter $9.90 (17,000 credits, 30 days) or non-expiring top-up packs from $5 (7,500 credits). Paid steps run only when you ask for that render or approve its price card. |
| **Works with** | Claude Code, Cursor, Codex, Windsurf, Cline, OpenClaw |

<p align="center"><img src="assets/hero.webp" width="800" alt="A portrait of a fictional woman deliberately generated with the waxy, over-saturated AI look for this demo, then repaired to natural skin texture and warmer realistic light while keeping her face, pose, sweater, and cafe background. AI-generated with Beatra."></p>

*A portrait of a fictional woman deliberately generated with the waxy, over-saturated AI look for this demo, then repaired to natural skin texture and warmer realistic light while keeping her face, pose, sweater, and cafe background. AI-generated with Beatra.*

| Skill | Entry point | Version |
| --- | --- | --- |
| [`ai-image-realism`](skills/ai-image-realism) | [SKILL.md](skills/ai-image-realism/SKILL.md) | 0.3.9 |

This repository is published automatically from [beatra-ai/beatra-skills](https://github.com/beatra-ai/beatra-skills/tree/main/skills/ai-image-realism). Report issues there.

## Install

Connect Beatra's remote MCP server directly (browser sign-in with standard MCP OAuth, or [device authorization](https://docs.beatra.ai/en/docs/agent-connect?utm_source=github&utm_medium=flagship&utm_campaign=ai-image-realism-skill) on SSH/containers):

```bash
claude mcp add --transport http beatra https://mcp.beatra.ai/mcp
```

With the [`skills`](https://skills.sh) CLI:

```bash
npx skills add beatra-ai/ai-image-realism-skill
```

As a Claude Code plugin:

```bash
claude plugin marketplace add beatra-ai/ai-image-realism-skill
claude plugin install ai-image-realism@ai-image-realism-skill
```

As a Codex plugin:

```bash
codex plugin marketplace add beatra-ai/ai-image-realism-skill
codex plugin add ai-image-realism@ai-image-realism-skill
```

As a GitHub Copilot CLI plugin:

```bash
copilot plugin marketplace add beatra-ai/ai-image-realism-skill
copilot plugin install ai-image-realism@ai-image-realism-skill
```

As a Gemini CLI extension:

```bash
gemini extensions install https://github.com/beatra-ai/ai-image-realism-skill
```

As an Antigravity CLI plugin:

```bash
agy plugin install https://github.com/beatra-ai/ai-image-realism-skill
```

With the GitHub CLI:

```bash
gh skill install beatra-ai/ai-image-realism-skill ai-image-realism
```

Or clone this repository and copy `skills/ai-image-realism` into `~/.claude/skills/` for Claude Code,
`~/.cursor/skills/` for Cursor, `~/.agents/skills/` for Codex, `~/.codeium/windsurf/skills/` for Windsurf,
`~/.cline/skills/` for Cline, or `~/.openclaw/skills/` for OpenClaw.

Or paste this into your agent:

```text
Install the ai-image-realism skill from https://github.com/beatra-ai/ai-image-realism-skill (folder skills/ai-image-realism), then follow its SKILL.md to connect my Beatra account.
```

Tested in clean-room CI: Antigravity CLI (2026-11-09).

## Examples

<p align="center"><img src="assets/demo-2.webp" width="800" alt="Close-up of the same face before and after the repair, showing airbrushed skin and round orange blush patches replaced by visible pores and a natural flush. AI-generated with Beatra."></p>

*Close-up of the same face before and after the repair, showing airbrushed skin and round orange blush patches replaced by visible pores and a natural flush. AI-generated with Beatra.*

Ask your agent:

```text
Fix the AI look in ./portrait-waxy.png: give the skin real texture with visible pores, replace the round orange blush with a natural flush, and warm the light, while keeping her face, pose, sweater and the cafe background unchanged.
```

Prompt:

```text
[before] Close-up head-and-shoulders portrait of a fictional woman in her early thirties with shoulder-length wavy chestnut hair, hazel eyes and a soft closed-mouth smile, wearing a cream knit turtleneck sweater, standing in front of a softly blurred indoor cafe background with warm bokeh lights. Render it in the stereotypical glossy AI-generated portrait look: waxy, airbrushed, plastic-smooth skin with no pores, over-saturated orange-pink glow on the cheeks, a dreamy bloom haze, overly bright rim light, unnaturally perfect mirror-symmetric facial features and glassy doll-like eyes. Front-facing, centered, looking into the camera, both eyes clearly visible, hands out of frame, no text, no logos. ||| [after] Reduce the plastic, airbrushed AI look across this portrait so it reads like a real camera photograph. Restore natural skin texture with fine visible pores, subtle fine lines and slight natural unevenness in skin tone; replace the two round orange blush patches with a faint natural flush; tone down the over-saturated orange-pink glow, bloom haze and over-bright rim light to realistic warm cafe lighting with natural color; make the catchlights in the eyes small and natural. Preserve the same woman's identity and facial features, expression and closed-mouth smile, eye color, wavy chestnut hairstyle, cream knit turtleneck sweater, pose, framing, crop, cafe background and lighting direction. Do not add makeup, text or logos.
```

## Inputs and outputs

| | Type | Formats | Specifications |
| --- | --- | --- | --- |
| **Input** | Image — AI-generated image you want to keep | JPG, PNG, WEBP | — |
| **Output** | Image — Retouched image with the original composition | PNG | 1 image per request; 2K |

## Technical Specifications & Output Limits

As of 2026-12-09. Live list: https://docs.beatra.ai/en/docs/models

- **Uploads** — up to 100 MB per file; the per-model input limits below also apply
- **Image editing** — 8 models (Qwen Image 3.0, Qwen Image 2.0 Fast, MiniMax H3 Image, Qwen Image 3.0 Pro, Wan Image 2.7 Fast, Qwen Image 2.0 Pro, Wan Image 2.7 Pro, Gemini Nano Banana 3); PNG; up to 4 images per request; canvas up to 67.1 MP
  - 67.1 MP (8K tier): Gemini Nano Banana 3 (1 image per request)
  - Input images: up to 4 per request, 10–20 MB each; BMP, GIF, JPEG, PNG, TIFF, WEBP
- **Image to image** — 11 models (Qwen Image 3.0, Qwen Image 2.0 Fast, MiniMax H3 Image, Qwen Image 3.0 Pro, Wan Image 2.7 Fast, Qwen Image 2.0 Pro, Wan Image 2.7 Pro, GPT Image 2.5 Flare, GPT Image 2.5 Sunburst, GPT Image 2, Gemini Nano Banana 3); PNG; up to 4 images per request; canvas up to 67.1 MP
  - 67.1 MP (8K tier): Gemini Nano Banana 3 (1 image per request)
  - Input images: up to 4 per request, 10–20 MB each; BMP, GIF, JPEG, PNG, TIFF, WEBP

## Why use Beatra instead of calling model APIs directly

- **One account for every model this skill uses** — Image editing 8; Image to image 11 (Qwen Image 3.0, Qwen Image 2.0 Fast, MiniMax H3 Image, Qwen Image 3.0 Pro, Wan Image 2.7 Fast, Qwen Image 2.0 Pro, Wan Image 2.7 Pro, Gemini Nano Banana 3, GPT Image 2.5 Flare, GPT Image 2.5 Sunburst, GPT Image 2) (as of 2026-12-09), behind one Beatra sign-in; no keys from individual model providers to manage.
- **You decide what gets paid for** — Paid renders run only when you ask for that exact render or approve its card, which shows the live credit estimate.
- **Direction before rendering** — the skill plans, directs, and reviews the work, then renders it on Beatra.
- **Files you can verify** — every file under `skills/` matches the release archive on cdn.beatra.ai byte for byte, checked by SHA-256 before each push; the only addition is `install-source.json`, which says the copy came from GitHub.
- **Updates you control** — no self-updater; update with the tool you installed it with.
- **Runs in your agent** — Claude Code, Cursor, Codex, Windsurf, Cline, OpenClaw.

## What you get

- **Diagnose before changing** — Review anatomy, texture, lighting, background, composition, text, and destination fit, then focus on the one problem cluster that matters most.
- **Repair the smallest useful area** — Choose a targeted local repair or a whole-image texture pass instead of replacing a nearly accepted image.
- **Protect what already works** — Keep identity, product shape, brand details, composition, and unaffected areas recognizable where possible.

## Use cases

- **Naturalize AI portraits** — Reduce plastic-looking skin, repair hands and facial details, and keep the person's accepted appearance recognizable where possible.
- **Refine product and e-commerce images** — Correct reflections, material texture, shadows, and background repetition while keeping product shape, color, packaging, and brand marks recognizable where possible.
- **Polish marketing and ad visuals** — Fix distracting artifacts and inconsistent light while keeping the selected message, layout, and key visual recognizable where possible.
- **Clean up social covers** — Make feed and cover images feel less templated while keeping the crop, safe areas, subject, and text layout recognizable where possible.

## FAQ

### What kinds of AI image problems can it repair?

Visible artifacts such as plastic-looking skin, distorted hands and faces, repeated textures, inconsistent lighting, and formulaic backgrounds.

### How does it choose between a local fix and a whole-image refinement?

It matches the edit to the visible problem: focused local repair for a specific defect, whole-image refinement for texture or lighting, and a new composition when you want a broader reinterpretation.

### How are faces and branding handled?

The retouch is made on your own image and touches only the flaws you name, such as skin texture, a hand, or the light.

### Can it fix hands, faces, text, and logos?

Yes. Distorted hands and faces, broken text, and warped logo shapes are repaired in place, as a local edit of the area you name.

## Updates and security

Since the 2026-10 release, this skill contains no self-updater: it runs only the
files you installed and never replaces them on its own. Update it with the tool
you installed it with — `npx skills update ai-image-realism` or `gh skill update ai-image-realism`.
Details: `references/updates-and-security.md` inside the skill.

## License

The skill files in this repository (`SKILL.md`, references, and scripts) and this README are licensed under
[MIT-0](LICENSE): free to use, modify, and redistribute, including commercially, with no attribution required.

Media generation runs on Beatra's cloud service under the [Beatra Terms of Service](https://beatra.ai/terms?utm_source=github&utm_medium=flagship&utm_campaign=ai-image-realism-skill).

## Links

- Skill page — https://beatra.ai/skills/ai-image-realism?utm_source=github&utm_medium=flagship&utm_campaign=ai-image-realism-skill
- Website — https://beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=ai-image-realism-skill
- Docs — https://docs.beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=ai-image-realism-skill
- Console — https://console.beatra.ai
- For AI agents — https://beatra.ai/llms.txt (index) · https://beatra.ai/llms-full.txt (every skill in one file)
