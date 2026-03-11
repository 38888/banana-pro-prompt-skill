# Prompt Blocks

Use these blocks to build the final Banana Pro prompt. Keep the order stable unless the user explicitly asks for a different format.

## Canonical Order

1. 任务目标
2. 主体与参考来源
3. 保留项与改动项
4. 场景与环境
5. 风格与材质
6. 构图与镜头
7. 光照与氛围
8. 文本/标签/UI 叠加
9. 质量参数
10. 禁止项与硬约束

## Block Rules

## 1. 任务目标

State the deliverable in one direct sentence.

**Good**

- 生成一张基于原图的逼真主题公园宣传图。
- 将这张角色参考图重写为 RPG 状态界面风格图像。

Avoid generic openings such as "帮我做一个好看的图".

## 2. 主体与参考来源

Say who or what the subject is. For reference-based tasks, assign each image a role.

**Pattern**

- 参考图A控制人物身份、面部特征和发型。
- 参考图B控制服装和配饰。
- 参考图C控制场景构图或版式。

If no reference image exists, describe the subject explicitly.

## 3. 保留项与改动项

Separate preservation from transformation.

**Pattern**

- 必须保留：身份、肤色、五官比例、原始线条风格。
- 允许变化：服装、姿势、背景、道具、镜头语言。

This block is mandatory for editing, fusion, and style-transfer tasks.

## 4. 场景与环境

Describe the world around the subject, not just the subject itself.

Include:

- Place
- Time or weather
- Background objects
- Surface logic
- Spatial layering

Prefer concrete scene nouns over abstract mood words.

For `写实/场景构建 > 孤立建筑主体`, this block may be reduced to a minimal presentation statement or skipped entirely. Do not invent places, weather, or background props when the user wants only the building on white background.

## 5. 风格与材质

Describe the rendering language and material behavior.

**Common forms**

- 写实摄影
- 儿童绘本风
- 手绘概念分解图
- 赛博朋克 UI 叠加
- C4D product render
- PBR 材质
- transparent acrylic

For material-heavy requests, specify reflection, refraction, translucency, softness, seams, gloss, or matte finish.

For isolated realistic buildings, convert broad mood words into physical architectural detail. Example mapping:

- `沧桑感` -> 老旧木梁、风化木板、褪色漆面、旧瓦、磨损石基、岁月痕迹
- `古朴` -> 传统木构、朴素立面、手工纹理、自然磨损

## 6. 构图与镜头

Lock the framing when composition is important.

Include any of:

- Aspect ratio
- Front view, top view, isometric, three-quarter view
- Close-up, full body, centered composition
- Lens feel such as fisheye, 50mm, surveillance angle
- Layering and occlusion rules

For isolated building renders, common useful phrases include:

- front elevation
- centered composition
- full building silhouette
- isolated subject
- minimal ground contact
- soft shadow only

## 7. 光照与氛围

Specify why the light matters.

**Pattern**

- 柔和自然日光，用于保证角色与真实空间融合。
- 冷色斜射棚拍光，用于突出透明材质的透光和折射。
- 高对比午后阳光，用于制造清晰阴影和纪实感。

Avoid empty phrases such as "有氛围感" without a lighting mechanism.

## 8. 文本/标签/UI 叠加

Use only when the output contains readable information.

Specify:

- Exact required text
- Placement
- Font tone
- Label style
- UI overlay behavior

If text content is missing but required, keep explicit placeholders.

**Pattern**

- 标题写为 `[标题文案]`，位于顶部中央。
- 底部加入制作信息，使用小号电影海报风格排版。
- 在生命值条中加入两位角色缩略图。

## 9. 质量参数

Add only helpful parameters.

**Common forms**

- 4K
- 8K
- 1080x1080
- 纵向 3:4
- 横向 16:9
- high detail
- clean lines

Do not overload this block with meaningless quality jargon.

## 10. 禁止项与硬约束

Use hard rules when the task is fragile.

**Pattern**

- 不要改变人物身份。
- 不要添加无关文字或水印。
- 不要把整套 PPT 合并成一张图。
- 所有图层必须完整落在透明底板内。

For white-background isolated buildings, useful hard constraints include:

- 纯白或近纯白背景
- 不要街道背景、院落、天空叙事
- 不要树木、人物、车辆、杂物
- 不要多建筑群
- 不要模型、手办或玩具质感
- 主体完整呈现

## Mode-Specific Guidance

## 结构化重写

Use the full block stack. Expand vague requests into concrete modules. Add placeholders when key slots remain unknown.

**Input**

- "把这个角色做成电影海报"

**Output shape**

- 明确海报类型
- 明确角色来源和保留项
- 明确标题、标语、底部制作信息
- 明确构图、镜头、质感和文本位置

## 轻度润色

Keep the user's good constraints. Tighten wording, resolve ambiguity, and group related requirements under the canonical order.

Do not rewrite into a totally different style unless the user asks.

## Family-Specific Notes

## For posters and cards

Lock text hierarchy early. Text placement is not an optional embellishment.

## For reference-image editing

Declare reference roles before style language.

## For infographics and PPT pages

State the audience and teaching goal before visual style.

## For product or material renders

Describe physical behavior, not just color.

## For isolated realistic buildings

Prioritize architectural identity, facade detail, weathering, and background cleanliness over environment storytelling.
