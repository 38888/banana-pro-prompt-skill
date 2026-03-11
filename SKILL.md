---
name: banana-pro-prompt-skill
description: Rewrite rough Chinese image ideas or existing draft prompts into precise, modular Nano Banana Pro or Banana Pro prompts. Use when the user asks to optimize, expand, refine, or rewrite Banana Pro prompts for text-to-image, reference-image editing, multi-image fusion, posters, cards, infographics, PPT pages, UI or text overlays, style transfer, camera effects, or other Banana Pro image generation and editing tasks. First clarify intent through adaptive multi-round questions with selectable options plus open-ended补充, then return one final prompt block.
---

# Banana Pro Prompt Skill

## Overview

Use this skill to convert rough user intent into Banana Pro style prompts that are explicit, modular, and constraint-driven.

Default to Chinese output. Keep necessary English technical terms such as `4K`, `PBR`, `C4D`, `HUD`, or `vector illustration style` only when they improve precision.

## Workflow

1. Identify the task family and input type.
2. Decide the mode:
   - Use `结构化重写` when the user gives a short idea, a sentence, or fragmented requirements. Prefer the adaptive clarification protocol and use up to 3 rounds.
   - Use `轻度润色` when the user already provides a prompt and asks to optimize, rewrite, or tighten it. Ask only 1-2 rounds when a missing detail would materially change the result; otherwise go straight to the final output.
3. Read only the needed references:
   - Read `references/task-families.md` to route the request.
   - Read `references/clarification-flow.md` before asking follow-up questions.
   - Read `references/question-checklists.md` only for the chosen task family.
   - Read `references/prompt-blocks.md` to assemble the final prompt.
4. If key intent is missing, run the adaptive clarification protocol:
   - Round 1 confirms the task goal and deliverable type.
   - Round 2 confirms hard constraints: preservation, allowed changes, exact text/data/UI, and reference-image roles.
   - Round 3 confirms style and presentation: style, material, layout, lens, composition, atmosphere, or page system.
5. Stop early when the user already gave enough information. Do not force all 3 rounds.
6. If the user does not answer a round, keep explicit placeholders such as `[主体]`, `[风格]`, `[标题文案]`, or `[参考图A的角色]` instead of inventing risky details.
7. Return the final result only after the clarification rounds end or are skipped. Do not emit intermediate prompt drafts after each round.
8. If the user asks for a realistic building on a white background with only the building itself, route it to `写实/场景构建 > 孤立建筑主体`. Do not auto-invent streets, sky, courtyard props, weather, or surrounding scenery unless the user explicitly asks for an environment version.

## Adaptive Clarification Protocol

Use the protocol in `references/clarification-flow.md`.

- Ask at most 1 core question or 1 tightly related question group per round.
- Present 2-4 realistic, mutually exclusive options first.
- Put the most likely or most usable option first, but never decide on the user's behalf.
- End every round with an explicit opening for correction, mixing, or free-form additions.
- If the user chooses options, absorb those choices explicitly into the final prompt.
- If the user rejects all options and gives free-form input, treat the free-form input as authoritative.

Use this exact clarification format:

```text
当前理解：
[one-sentence restatement of the current understanding]

第N轮确认：
[goal of this round]

可直接选择：
1. ...
2. ...
3. ...

也可以补充：
[invite the user to correct, mix options, or describe their real intent]
```

## Critical Gaps

Ask first when any of these are unclear and likely to change the result:

- Who the subject is, or what each reference image controls
- What must stay unchanged, and what may change
- What the deliverable is: poster, wallpaper, card, infographic, PPT page, figurine render, scene image, and so on
- What exact text, data, labels, or UI overlay must appear
- What each image does in a multi-image workflow
- Whether a building request is an isolated white-background subject render or a full environment scene

If the request is still usable without a reply, write a draft with explicit placeholders and continue.

## Reference Image Rules

For any reference-based task:

- State what each reference image controls before writing style details.
- For multi-image fusion tasks, assign a unique role to every input image and say that role explicitly.
- Separate `must preserve` items from `allowed changes`.
- Lock identity, facial features, linework, clothing, pose, background, or composition when the user expects preservation.
- Write layout ratio, viewpoint, lens feel, placement of text, and aspect ratio explicitly when they are core to the result.
- Never say only "keep the style." Specify what that means in practice.
- For reference-based tasks, resolve image roles and preservation rules in Round 2 unless the user already specified them.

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
- If the user answered clarification rounds, reflect those choices in the final prompt instead of restating generic defaults.
- If the user did not answer a needed round, keep the unresolved slots explicit in both `需补充信息` and the final prompt block.
- For `写实/场景构建 > 孤立建筑主体`, weaken or skip `场景与环境` when the user wants only the building on white background. Prioritize building identity, weathered material detail, isolated composition, and white-background cleanliness over environment storytelling.
- If the user asks for white background and only the building, explicitly write constraints such as `纯白或近纯白背景`, `主体完整呈现`, `无街景`, `无院落`, `无额外人物`, `无树木车辆杂物`, and allow only minimal ground contact or soft shadow unless the user forbids all shadows.
- Translate abstract mood words such as `沧桑感` into physical cues: old beams, weathered wood planks, faded paint, aged roof tiles, worn stone base, surface erosion, and visible age marks.

## Task Routing

Route the request into one of six fixed families in `references/task-families.md`:

1. 写实/场景构建
2. 参考图编辑/身份保留/多角色扩展
3. 产品化/周边化/材质化/展示图
4. 海报/卡片/名片/封面/电影海报
5. 信息图/流程图/PPT/教育版式
6. 风格迁移/特殊镜头/视觉特效/构图变体

If a request spans multiple families, choose the dominant family first and borrow only the missing blocks from the secondary family.

Example routing:

- `生成一个真实的古代客栈，只有这个建筑，白底图，整体有风吹日晒后的沧桑木质感`
  - Route to `写实/场景构建 > 孤立建筑主体`
  - Do not reroute to `产品化/展示图` unless the user explicitly asks for model, figurine, packaging, or product-shot behavior
