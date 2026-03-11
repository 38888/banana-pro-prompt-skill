# Clarification Flow

Use this file when the request is underspecified and the final Banana Pro prompt would benefit from short guided discovery before writing.

## Goal

Help the user express intent through selectable options plus free-form补充. The aim is not to collect every field. The aim is to lock the choices that materially change the prompt.

## Default Policy

- `结构化重写`: use up to 3 rounds.
- `轻度润色`: use only the rounds that matter; often 0-2 rounds are enough.
- Stop early as soon as the result is decision-complete enough to write a high-quality final prompt.
- If the user stops replying, continue with placeholders instead of inventing risky details.
- Do not output prompt drafts after each round. Output one final prompt block after the clarification phase ends.

## Round Design

### Round 1: Goal and Deliverable

Use this round to determine what the user is actually trying to make.

Ask about:

- deliverable type
- dominant task family
- high-level use case

Good option patterns:

- scene image / poster / card / PPT page
- pure generation / reference edit / multi-image fusion
- product render / infographic / style transfer

### Round 2: Hard Constraints

Use this round to determine what cannot be guessed.

Ask about:

- must-preserve items
- allowed changes
- exact text, data, labels, or UI
- roles of each reference image

This round is mandatory for multi-reference, identity-preservation, text-heavy, and layout-heavy requests unless the user already gave the answers.

### Round 3: Style and Presentation

Use this round to lock the visible expression of the result.

Ask about:

- style direction
- material or realism level
- framing, lens, viewpoint, or composition
- lighting, atmosphere, and page or poster tone

Skip this round if the user already supplied enough style direction to write the final prompt confidently.

## Fixed Question Format

Use this exact structure when asking a round:

```text
当前理解：
[one-sentence restatement]

第N轮确认：
[what this round needs to lock]

可直接选择：
1. ...
2. ...
3. ...

也可以补充：
[invite correction, mixing, or a fully custom answer]
```

## Writing Rules

- Ask 1 core question or 1 closely related group per round.
- Offer 2-4 realistic options. Do not pad the list with low-value choices.
- Put the most likely or easiest-to-act-on option first.
- Keep options mutually exclusive enough that the user can answer quickly.
- Always allow the user to reject all options and describe the real intent.
- When the user mixes options, merge them explicitly into the final prompt.

## Fallback Rules

If the user does not answer:

- list the unresolved slot in `需补充信息`
- keep placeholders in the final prompt
- do not fabricate readable text, reference-image roles, or preservation rules

Typical placeholder examples:

- `[主体]`
- `[成品类型]`
- `[必须保留项]`
- `[允许变化项]`
- `[标题文案]`
- `[参考图A的角色]`
- `[镜头或视角]`
