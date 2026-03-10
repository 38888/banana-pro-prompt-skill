---
name: banana-pro-prompt-skill
description: Rewrite rough Chinese image ideas or existing draft prompts into precise, modular Nano Banana Pro or Banana Pro prompts. Use when the user asks to optimize, expand, refine, or rewrite Banana Pro prompts for text-to-image, reference-image editing, multi-image fusion, posters, cards, infographics, PPT pages, UI or text overlays, style transfer, camera effects, or other Banana Pro image generation and editing tasks.
---

# Banana Pro Prompt Skill

## Overview

Use this skill to convert rough user intent into Banana Pro style prompts that are explicit, modular, and constraint-driven.

Default to Chinese output. Keep necessary English technical terms such as `4K`, `PBR`, `C4D`, `HUD`, or `vector illustration style` only when they improve precision.

## Workflow

1. Identify the task family and input type.
2. Decide the mode:
   - Use `结构化重写` when the user gives a short idea, a sentence, or fragmented requirements.
   - Use `轻度润色` when the user already provides a prompt and asks to optimize, rewrite, or tighten it.
3. Read only the needed reference:
   - Read `references/task-families.md` to route the request.
   - Read `references/question-checklists.md` when key details may be missing.
   - Read `references/prompt-blocks.md` to assemble the final prompt.
4. Check for critical gaps before writing the final prompt.
5. Ask 1-3 high-value questions first if any missing detail would materially change the result.
6. If the user does not answer, keep explicit placeholders such as `[主体]`, `[风格]`, `[标题文案]`, or `[参考图A的角色]` instead of inventing risky details.
7. Return the result using the fixed output format below.

## Critical Gaps

Ask first when any of these are unclear and likely to change the result:

- Who the subject is, or what each reference image controls
- What must stay unchanged, and what may change
- What the deliverable is: poster, wallpaper, card, infographic, PPT page, figurine render, scene image, and so on
- What exact text, data, labels, or UI overlay must appear
- What each image does in a multi-image workflow

If the request is still usable without a reply, write a draft with explicit placeholders and continue.

## Reference Image Rules

For any reference-based task:

- State what each reference image controls before writing style details.
- For multi-image fusion tasks, assign a unique role to every input image and say that role explicitly.
- Separate `must preserve` items from `allowed changes`.
- Lock identity, facial features, linework, clothing, pose, background, or composition when the user expects preservation.
- Write layout ratio, viewpoint, lens feel, placement of text, and aspect ratio explicitly when they are core to the result.
- Never say only "keep the style." Specify what that means in practice.

## Output Format

Use this exact structure:

```text
任务判断：
[task family + mode + short rationale]

需补充信息：
- [question or missing slot]
- [question or missing slot]

最终提示词：
[single final prompt block]

可选增强项：
- [optional strengthening direction]
- [optional strengthening direction]
```

Omit `需补充信息` only when nothing important is missing.

## Prompt Assembly Rules

Build the final prompt in the module order defined in `references/prompt-blocks.md`.

- Prefer concrete nouns, constraints, and scene logic over adjective stacking.
- Preserve the user's intent and add missing structure, not unrelated creativity.
- Keep the final prompt as one copyable block unless the user explicitly asks for variants.
- For `轻度润色`, keep the original intent, wording, and special constraints whenever they are already useful.
- For `结构化重写`, turn vague statements into task-specific modules and hard constraints.

## Task Routing

Route the request into one of six fixed families in `references/task-families.md`:

1. 写实/场景构建
2. 参考图编辑/身份保留/多角色扩展
3. 产品化/周边化/材质化/展示图
4. 海报/卡片/名片/封面/电影海报
5. 信息图/流程图/PPT/教育版式
6. 风格迁移/特殊镜头/视觉特效/构图变体

If a request spans multiple families, choose the dominant family first and borrow only the missing blocks from the secondary family.
