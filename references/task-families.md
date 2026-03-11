# Task Families

Use this file to classify the request before writing the final prompt. Pick one dominant family. Borrow from another family only when needed.

## 1. 写实/场景构建

**Use when**

- The user wants a full scene, environment, or lifestyle image from text.
- The output depends on believable space, atmosphere, lighting, and staging.
- The user wants a realistic building or architectural subject rendered as the main subject.

**Common triggers**

- "生成一个场景"
- "拍成真实照片"
- "做成主题公园/室内/街头/房间/电影场景"
- "白底建筑"
- "只要建筑主体"
- "古代客栈白底图"
- "建筑立面展示"
- "单体建筑真实渲染"

**What to lock**

- Main subject
- Environment
- Time of day or weather
- Camera angle and framing
- Realism level

### 子分支：孤立建筑主体

Use this branch when:

- The user wants a real-looking single building on white or near-white background.
- The user explicitly says only the building itself, no surrounding environment, no street scene, or no extra objects.
- The user wants architectural realism rather than product-shot toy or model behavior.

What to lock:

- Building type and architectural identity
- Era or regional cues
- Degree and type of weathering
- Front elevation, three-quarter, or facade presentation
- White-background cleanliness and whether soft shadow is allowed

Do not default to:

- street scene
- courtyard props
- sky or weather storytelling
- multiple buildings
- product-display language

Boundary with `产品化/周边化/材质化/展示图`:

- Stay in this branch for real buildings, facade studies, and isolated architectural subjects.
- Switch to `产品化/周边化/材质化/展示图` only when the user clearly wants model, maquette, toy, packaging, merch, or product-shot behavior.

**Typical build**

- 任务目标
- 主体与场景
- 环境细节
- 风格与材质
- 构图与镜头
- 光照与氛围
- 质量参数

For `孤立建筑主体`, adapt the build to:

- 任务目标
- 主体与建筑特征
- 保留项与白底约束
- 风格与材质
- 构图与镜头
- 光照与氛围
- 质量参数
- 禁止项

**README patterns**

- 人物分身术
- 自定义主题公园
- 超级英雄室内设计
- 对童年的自己治疗
- 真实古代客栈白底主体图

## 2. 参考图编辑/身份保留/多角色扩展

**Use when**

- One or more reference images control identity, pose, linework, or styling.
- The user wants editing rather than pure invention.

**Common triggers**

- "根据参考图"
- "保留原图人物"
- "多张图融合"
- "不要改变身份"

**What to lock**

- Which image controls identity
- Which image controls clothing, pose, makeup, layout, or scene
- Must preserve items
- Allowed changes

**Typical build**

- 任务目标
- 主体与参考来源
- 保留项与改动项
- 场景与环境
- 风格与材质
- 构图与镜头
- 文本或UI叠加
- 硬约束

**README patterns**

- 游戏角色状态界面
- 创建星座图
- 图片变手机壁纸
- 电脑桌面吉祥物

## 3. 产品化/周边化/材质化/展示图

**Use when**

- The user wants an object turned into a product, figurine, material study, package, display render, or physical artifact.
- The result depends on material realism, product lighting, and presentation angle.

**Common triggers**

- "做成手办"
- "做成亚克力板"
- "做成材质球/毛绒玩具/包装盒"
- "产品摄影"

**What to lock**

- Object form
- Material behavior
- Display angle
- Studio or product environment
- Packaging or merchandising details

**Typical build**

- 任务目标
- 主体与物理形态
- 材质说明
- 展示环境
- 构图与镜头
- 光照与渲染
- 质量参数
- 禁止项

**README patterns**

- 精美亚克力板
- 蓬松毛绒玩具
- 蓬松充气玩具
- 字体logo设计

## 4. 海报/卡片/名片/封面/电影海报

**Use when**

- The output is a designed layout with text hierarchy, title, metadata, or marketing presentation.

**Common triggers**

- "做成海报"
- "做成名片"
- "做成卡片"
- "封面"

**What to lock**

- Output type
- Text hierarchy
- Exact text that must appear
- Visual style
- Aspect ratio and composition

**Typical build**

- 任务目标
- 版式目标
- 主体与背景
- 风格与材质
- 文本与标签
- 构图与镜头
- 质量参数
- 印刷或排版约束

**README patterns**

- 浮世绘闪卡
- 赛博风格名片
- 制作电影海报
- 金句卡片

## 5. 信息图/流程图/PPT/教育版式

**Use when**

- The image must explain information, compare data, or teach content.
- The layout and labeling matter as much as the artwork.

**Common triggers**

- "流程图"
- "信息图"
- "PPT"
- "小报"
- "报告海报"

**What to lock**

- Audience
- Information hierarchy
- Required labels or data
- Page count or page scope
- Consistent style across pages

**Typical build**

- 任务目标
- 受众与用途
- 页面或版面结构
- 必须出现的信息
- 风格系统
- 图表或标签规则
- 输出限制

**README patterns**

- 根据文章制作PPT
- 儿童识字小报
- 睡眠报告海报
- 根据文档生成流程图

## 6. 风格迁移/特殊镜头/视觉特效/构图变体

**Use when**

- The core of the request is a visual treatment, camera effect, or style translation.
- The result depends on distortion, rendering language, or compositional gimmicks.

**Common triggers**

- "鱼眼"
- "漫画风"
- "核爆切面"
- "赛博朋克监控界面"
- "Pixar 风格"

**What to lock**

- Transformation target
- Original subject
- Specific effect mechanism
- Composition gimmick
- Rendering fidelity

**Typical build**

- 任务目标
- 主体与变换目标
- 风格与效果机制
- 构图与镜头
- 光照与氛围
- 质量参数
- 禁止项

**README patterns**

- 鱼眼镜头视角图像
- 切割带有卡通爆炸效果的物体
- 漫画风格转换
- PIXAR风格图片
