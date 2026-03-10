# Banana Pro Prompt Skill

Banana Pro / Nano Banana Pro 提示词技能。

它的作用是把用户的简单描述、零散需求，或者已有的草稿提示词，重写成更清晰、更模块化、更贴近 Banana Pro 出图习惯的高质量提示词。

## 适合什么场景

- 把一句简单中文描述扩写成可直接使用的 Banana Pro 提示词
- 优化已有提示词，保留原意但写得更专业
- 处理参考图编辑、身份保留、多图融合
- 处理海报、卡片、名片、封面、电影海报
- 处理信息图、流程图、PPT 页面、教育版式
- 处理风格迁移、特殊镜头、视觉特效、构图变体

## 核心特性

- 双模式输出
  - `结构化重写`：适合一句话需求、模糊需求、零散需求
  - `轻度润色`：适合已有提示词的优化、重写、精炼
- 默认中文输出，必要时保留 `4K`、`PBR`、`C4D`、`HUD` 等英文技术词
- 对 Banana Pro 常见任务做了任务路由，而不是单纯堆砌形容词
- 信息不足时会先追问关键槽位
- 如果用户不补充，会保留显式占位符，例如 `[主体]`、`[标题文案]`
- 固定输出结构，便于直接复制或继续细化

## 输出格式

默认按以下结构返回：

```text
任务判断：
[任务类型 + 模式 + 简短判断]

需补充信息：
- [缺失槽位]

最终提示词：
[可直接复制的提示词]

可选增强项：
- [可进一步强化的方向]
```

## 支持的任务族

1. 写实/场景构建
2. 参考图编辑/身份保留/多角色扩展
3. 产品化/周边化/材质化/展示图
4. 海报/卡片/名片/封面/电影海报
5. 信息图/流程图/PPT/教育版式
6. 风格迁移/特殊镜头/视觉特效/构图变体

## 仓库结构

```text
banana-pro-prompt-skill/
├── SKILL.md
├── README.md
├── agents/
│   └── openai.yaml
└── references/
    ├── task-families.md
    ├── prompt-blocks.md
    └── question-checklists.md
```

## 文件说明

- `SKILL.md`
  - 技能主入口，定义触发条件、工作流、输出格式和参考图规则
- `references/task-families.md`
  - 任务分类与路由规则
- `references/prompt-blocks.md`
  - Banana Pro 常用模块写法和固定拼装顺序
- `references/question-checklists.md`
  - 需要先追问的关键问题清单
- `agents/openai.yaml`
  - UI 元数据

## 使用方式

最稳妥的方式是显式调用：

```text
$banana-pro-prompt-skill 把这句话改成 Banana Pro 提示词：一个女生在雨夜东京街头，做成电影海报感
```

```text
$banana-pro-prompt-skill 优化这个提示词，保留原意但写得更专业：
把图片变成赛博朋克风名片，蓝粉色发光，像未来科技公司
```

```text
$banana-pro-prompt-skill 我有三张参考图：
A 控制人物身份和脸
B 控制服装和配饰
C 控制海报构图
帮我写一个 Banana Pro 提示词，做成电影海报
```

## 安装方式

### 方式一：作为 repo-local skill 使用

将这个仓库放到你的项目目录下，并保证路径类似：

```text
your-project/
└── skills/
    └── banana-pro-prompt-skill/
```

也就是把当前仓库内容作为 `banana-pro-prompt-skill` 这个技能目录使用。

### 方式二：作为全局 skill 使用

将本仓库复制到你的 Codex skills 目录中，例如：

```text
$CODEX_HOME/skills/banana-pro-prompt-skill
```

## 设计思路

这个技能不是“万能润色器”，而是一个面向 Banana Pro 的提示词编排器。它会优先把需求拆成以下模块：

- 任务目标
- 主体与参考来源
- 保留项与改动项
- 场景与环境
- 风格与材质
- 构图与镜头
- 光照与氛围
- 文本/标签/UI 叠加
- 质量参数
- 禁止项与硬约束

这样写的好处是：

- 更接近 Banana Pro 示例的表达方式
- 更适合参考图、多图融合、版式化任务
- 更容易继续人工微调