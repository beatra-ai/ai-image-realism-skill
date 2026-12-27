# AI Image Realism Skill

[English](./README.md) | 简体中文 | [日本語](./README.ja.md)

> 👉 也看看 [AI Image Generator Skill](https://github.com/beatra-ai/ai-image-generator-skill)

修复 AI 图片的塑料感、手指与面部破绽、重复纹理和光影不协调，尽量保留人物、商品与原有构图，让已选图片更自然可信，在 Claude Code、Cursor、Codex、Windsurf、Cline 或 OpenClaw 里直接完成。

> [!IMPORTANT]
> 生成需要 [Beatra](https://beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=ai-image-realism-skill) 账号并消耗积分，安装本身不收费。

| 问题 | 回答 |
| --- | --- |
| **能做什么** | 修复AI图片的塑料感、手指与面部破绽、重复纹理和光影违和，尽量保留人物、商品与原有构图，让已选图片更自然可信。 |
| **底层模型** | Qwen Image 3.0、Qwen Image 2.0 Fast、MiniMax H3 Image、Qwen Image 3.0 Pro、Wan Image 2.7 Fast、Qwen Image 2.0 Pro、Wan Image 2.7 Pro、Gemini Nano Banana 3、GPT Image 2.5 Flare、GPT Image 2.5 Sunburst、GPT Image 2 |
| **运行要求** | Python 3.10+，以及能加载 `SKILL.md` 的 Agent |
| **费用** | 安装免费。Beatra 新账号赠送 600 初始积分（不过期）。支持单次购买、不自动续费（国际站 Starter $9.90 含 17,000 积分/30 天，加量包 $5 起永不过期；中国站 ¥29 起）。仅在你明确要求该次生成或批准确认卡后才扣费。 |
| **支持的 Agent** | Claude Code、Cursor、Codex、Windsurf、Cline、OpenClaw |

<p align="center"><img src="assets/hero.webp" width="800" alt="一张虚构女性的肖像，为了这个演示特意生成了蜡质皮肤、过饱和的 AI 感，修复后皮肤纹理和光线变得自然，脸、姿势、毛衣和咖啡馆背景都保持不变。由 Beatra AI 生成。"></p>

*一张虚构女性的肖像，为了这个演示特意生成了蜡质皮肤、过饱和的 AI 感，修复后皮肤纹理和光线变得自然，脸、姿势、毛衣和咖啡馆背景都保持不变。由 Beatra AI 生成。*

| Skill | Entry point | Version |
| --- | --- | --- |
| [`ai-image-realism`](skills/ai-image-realism) | [SKILL.md](skills/ai-image-realism/SKILL.md) | 0.3.9 |

本仓库由 [beatra-ai/beatra-skills](https://github.com/beatra-ai/beatra-skills/tree/main/skills/ai-image-realism) 自动发布，问题请到那里反馈。

## 安装

直接连接 Beatra 远程 MCP 服务（支持标准 MCP OAuth 浏览器登录授权，SSH/容器环境可用[设备码连接](https://docs.beatra.cn/zh/docs/agent-connect?utm_source=github&utm_medium=flagship&utm_campaign=ai-image-realism-skill)）：

```bash
claude mcp add --transport http beatra https://mcp.beatra.ai/mcp
```

使用 [`skills`](https://skills.sh) CLI：

```bash
npx skills add beatra-ai/ai-image-realism-skill
```

作为 Claude Code 插件：

```bash
claude plugin marketplace add beatra-ai/ai-image-realism-skill
claude plugin install ai-image-realism@ai-image-realism-skill
```

作为 Codex 插件：

```bash
codex plugin marketplace add beatra-ai/ai-image-realism-skill
codex plugin add ai-image-realism@ai-image-realism-skill
```

作为 GitHub Copilot CLI 插件：

```bash
copilot plugin marketplace add beatra-ai/ai-image-realism-skill
copilot plugin install ai-image-realism@ai-image-realism-skill
```

作为 Gemini CLI 扩展：

```bash
gemini extensions install https://github.com/beatra-ai/ai-image-realism-skill
```

作为 Antigravity CLI 插件：

```bash
agy plugin install https://github.com/beatra-ai/ai-image-realism-skill
```

使用 GitHub CLI：

```bash
gh skill install beatra-ai/ai-image-realism-skill ai-image-realism
```

也可以克隆本仓库，把 `skills/ai-image-realism` 复制到 `~/.claude/skills/`（Claude Code）、`~/.cursor/skills/`（Cursor）、`~/.agents/skills/`（Codex）、`~/.codeium/windsurf/skills/`（Windsurf）、`~/.cline/skills/`（Cline）或 `~/.openclaw/skills/`（OpenClaw）。

或者把下面这段话发给你的 Agent：

```text
从 https://github.com/beatra-ai/ai-image-realism-skill 安装 ai-image-realism skill（目录 skills/ai-image-realism），然后按它的 SKILL.md 连接我的 Beatra 账号。
```

干净环境实测通过：Antigravity CLI (2026-11-09)。

## 效果示例

<p align="center"><img src="assets/demo-2.webp" width="800" alt="同一张脸修复前后的特写：磨皮般的皮肤和两团圆形橙色腮红，换成了看得见毛孔的皮肤和自然的红润。由 Beatra AI 生成。"></p>

*同一张脸修复前后的特写：磨皮般的皮肤和两团圆形橙色腮红，换成了看得见毛孔的皮肤和自然的红润。由 Beatra AI 生成。*

在你的 Agent 里这样说：

```text
修掉 ./portrait-waxy.png 里的 AI 感：让皮肤有真实的毛孔质感，把圆圆的橘色腮红换成自然的红晕，光线调暖一点，但脸、姿势、毛衣和咖啡馆背景都不要变。
```

提示词：

```text
[before] Close-up head-and-shoulders portrait of a fictional woman in her early thirties with shoulder-length wavy chestnut hair, hazel eyes and a soft closed-mouth smile, wearing a cream knit turtleneck sweater, standing in front of a softly blurred indoor cafe background with warm bokeh lights. Render it in the stereotypical glossy AI-generated portrait look: waxy, airbrushed, plastic-smooth skin with no pores, over-saturated orange-pink glow on the cheeks, a dreamy bloom haze, overly bright rim light, unnaturally perfect mirror-symmetric facial features and glassy doll-like eyes. Front-facing, centered, looking into the camera, both eyes clearly visible, hands out of frame, no text, no logos. ||| [after] Reduce the plastic, airbrushed AI look across this portrait so it reads like a real camera photograph. Restore natural skin texture with fine visible pores, subtle fine lines and slight natural unevenness in skin tone; replace the two round orange blush patches with a faint natural flush; tone down the over-saturated orange-pink glow, bloom haze and over-bright rim light to realistic warm cafe lighting with natural color; make the catchlights in the eyes small and natural. Preserve the same woman's identity and facial features, expression and closed-mouth smile, eye color, wavy chestnut hairstyle, cream knit turtleneck sweater, pose, framing, crop, cafe background and lighting direction. Do not add makeup, text or logos.
```

## 输入与输出

| | 类型 | 格式 | 规格 |
| --- | --- | --- | --- |
| **输入** | 图片：想继续使用的 AI 图片 | JPG、PNG、WEBP | — |
| **输出** | 图片：保留原有构图的精修图 | PNG | 单次 1 张；2K |

## 技术规格与输出限制

截至 2026-12-09。实时列表：https://docs.beatra.ai/zh/docs/models

- **上传** — 单个文件最大 100 MB；同时适用下方各模型的输入限制
- **图片编辑** — 8 个模型（Qwen Image 3.0、Qwen Image 2.0 Fast、MiniMax H3 Image、Qwen Image 3.0 Pro、Wan Image 2.7 Fast、Qwen Image 2.0 Pro、Wan Image 2.7 Pro、Gemini Nano Banana 3）；PNG；单次最多 4 张；画布最大 67.1 MP
  - 67.1 MP（8K 档）：Gemini Nano Banana 3（单次 1 张）
  - 输入图片：单次最多 4 张，每张 10–20 MB；BMP、GIF、JPEG、PNG、TIFF、WEBP
- **图生图** — 11 个模型（Qwen Image 3.0、Qwen Image 2.0 Fast、MiniMax H3 Image、Qwen Image 3.0 Pro、Wan Image 2.7 Fast、Qwen Image 2.0 Pro、Wan Image 2.7 Pro、GPT Image 2.5 Flare、GPT Image 2.5 Sunburst、GPT Image 2、Gemini Nano Banana 3）；PNG；单次最多 4 张；画布最大 67.1 MP
  - 67.1 MP（8K 档）：Gemini Nano Banana 3（单次 1 张）
  - 输入图片：单次最多 4 张，每张 10–20 MB；BMP、GIF、JPEG、PNG、TIFF、WEBP

## 为什么用 Beatra，而不是直接调用模型 API

- **一个账号用到本 skill 的全部模型** — 图片编辑 8；图生图 11（Qwen Image 3.0、Qwen Image 2.0 Fast、MiniMax H3 Image、Qwen Image 3.0 Pro、Wan Image 2.7 Fast、Qwen Image 2.0 Pro、Wan Image 2.7 Pro、Gemini Nano Banana 3、GPT Image 2.5 Flare、GPT Image 2.5 Sunburst、GPT Image 2）（截至 2026-12-09），一次 Beatra 登录即可使用，不必分别管理各家模型的 key。
- **花不花钱由你决定** — 只有你明确要求这次生成，或批准显示实时积分估算的确认卡后才会付费。
- **先策划，再生成** — skill 先帮你规划、指导和检查，再在 Beatra 上生成。
- **文件可以核验** — `skills/` 下的每个文件都与 cdn.beatra.ai 上的发布归档逐字节一致，每次推送前用 SHA-256 校验；另外只多一个 `install-source.json`，标明这份来自 GitHub。
- **更新由你掌控** — 不含自更新程序；用安装时的工具更新。
- **在你的 Agent 里运行** — Claude Code、Cursor、Codex、Windsurf、Cline、OpenClaw。

## 你能得到什么

- **先诊断，再动图** — 从解剖、材质、光影、背景、构图、文字和发布尺寸中，找出最影响真实感的一组问题。
- **能局部修，就不整张重来** — 局部缺陷做定点修复，全图质感和光影问题做整体精修，避免破坏接近成稿的画面。
- **保护已经满意的部分** — 尽量保留人物特征、商品外形、品牌细节、原有构图和无关区域。

## 适用场景

- **AI人像去塑料感** — 改善皮肤、头发、手指和面部细节，尽量保留人物已经确认的长相与神态。
- **商品图与电商图精修** — 修整反光、材质、阴影和重复背景，尽量保留商品外形、颜色、包装与品牌标识。
- **营销图与广告素材润色** — 处理违和细节和不统一光影，尽量保留所选信息层级、版式和主视觉。
- **小红书与社交封面去AI感** — 降低模板化和生成感，尽量保留裁切、安全区、主体和文字布局。

## 常见问题

### 可以修哪些常见的AI图片问题？

主要修复塑料感、手指和面部异常、重复纹理、光影不统一与模板化背景。

### 如何选择局部修复、全图精修或重新构图？

会按可见问题选择处理方式：明确破绽用局部修复，质感或光影问题用全图精修，需要更大幅度创意变化时再重新构图。

### 人物长相和商品品牌怎么处理？

精修在你的原图上进行，只改你指出的问题，比如皮肤质感、手指或光影。

### 能修手指、面部、文字和 Logo 吗？

能。畸形的手指和面部、错乱的文字和变形的标识，都在你指出的区域里局部修复。

## 更新与安全

自 2026 年 10 月的版本起，本 skill 不再包含自更新程序：它只运行你安装的文件，从不自行替换。
请用安装时的工具更新——`npx skills update ai-image-realism` 或 `gh skill update ai-image-realism`。
详见 skill 内的 `references/updates-and-security.md`。

## 许可证

本仓库的 Skill 文件（`SKILL.md`、参考文档和脚本）与本 README 采用 [MIT-0](LICENSE) 许可：可自由使用、修改和再分发，包括商用，无需署名。

内容生成在 Beatra 云端完成，适用 [Beatra 服务条款](https://www.beatra.cn/terms?utm_source=github&utm_medium=flagship&utm_campaign=ai-image-realism-skill)。

## 相关链接

- Skill 详情页 — https://www.beatra.cn/skills/ai-image-realism?utm_source=github&utm_medium=flagship&utm_campaign=ai-image-realism-skill
- 官网 — https://www.beatra.cn?utm_source=github&utm_medium=flagship&utm_campaign=ai-image-realism-skill
- 文档 — https://docs.beatra.cn?utm_source=github&utm_medium=flagship&utm_campaign=ai-image-realism-skill
- 控制台 — https://console.beatra.cn
- 给 AI Agent 读的说明 — https://www.beatra.cn/llms.txt （索引）· https://www.beatra.cn/llms-full.txt （全部 skill 合成一个文件）

- 微信小程序 — 国内用户微信扫码使用

<img src="assets/beatra-mini-program-qr.jpg" alt="Beatra 微信小程序码" width="160">
