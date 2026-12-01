# nanmingzi

`nanmingzi` 是一个 PPT 相关的 AI Agent 技能集合。仓库当前包含两个独立技能：一个负责从资料策划并制作或重构可编辑 PPTX，另一个只负责生成可交给 PPT 制作者使用的逐页大纲。

## 功能

### `ppt-story-designer`

- 从原始资料梳理内容结构，并按阶段完成视觉方向、可编辑试制和完整 PPTX。
- 支持标准模式和高视觉模式；高视觉模式会在完整重构前增加全篇视觉稿环节。
- 支持根据幻灯片图片高保真重构原生、可编辑的演示文稿。
- 提供内容与视觉、场景配色、全篇视觉稿流程、可编辑制作与验收等参考规范。
- 明确区分原始资料、确认文字稿和确认视觉稿的用途，并要求对目标应用的兼容性结论基于实际检查。

### `wkj-ppt-outline-creator`

- 根据主题、目标、受众或已有素材生成逐页 PPT 大纲。
- 输出方案概览、页级大纲和结尾检查。
- 为教学课件、工作汇报、产品或项目方案、公开演讲、答辩或评审等场景提供结构适配。
- 只负责演示文稿的内容规划，不直接生成或编辑 PPTX 文件。

## 目录结构

```text
.
├── ppt-story-designer/
│   ├── SKILL.md
│   ├── agents/
│   │   └── openai.yaml
│   └── references/
│       ├── editable-pptx.md
│       ├── image-first-workflow.md
│       ├── palettes.md
│       └── story-and-style.md
└── wkj-ppt-outline-creator/
    ├── SKILL.md
    └── agents/
        └── openai.yaml
```

- `SKILL.md`：技能名称、适用范围和执行规则。
- `agents/openai.yaml`：界面显示名称、简短说明和默认提示词。
- `references/`：`ppt-story-designer` 在对应阶段按需读取的补充规范。

## 获取与使用

克隆仓库：

```bash
git clone https://github.com/wunanmingzi-hash/nanmingzi.git
cd nanmingzi
```

仓库未提供安装脚本、包管理清单或独立运行入口。使用时，需要在支持此类 `SKILL.md` 技能目录的 Agent 环境中导入所需的完整技能目录，并按该环境的技能调用方式使用。不要只复制 `ppt-story-designer/SKILL.md`，因为它会按相对路径读取 `references/` 中的文件。

仓库中声明的默认调用示例：

```text
请用 $ppt-story-designer 根据我的资料选择合适流程，先完成内容结构和视觉试制，再交付可编辑 PPTX。
```

```text
Use $wkj-ppt-outline-creator to create a page-by-page PPT outline from my topic, audience, goal, and source material.
```

## 配置与依赖

- 两个技能的名称、说明和执行规则位于各自的 `SKILL.md`。
- 界面元数据和默认提示词位于各自的 `agents/openai.yaml`。
- `ppt-story-designer` 明确要求当前环境提供 `Presentations` 技能；需要生成或修改位图视觉时还会使用 `imagegen` 技能。
- 仓库当前没有环境变量、密钥、配置模板或第三方软件包依赖清单。

## 注意事项

- `ppt-story-designer` 和 `wkj-ppt-outline-creator` 的职责不同：前者面向分阶段的 PPTX 策划、制作和重构，后者只产出文字大纲。
- `ppt-story-designer` 要求正文、表格、图表和信息关系使用符合约定的可编辑对象，不能用整页图片或含文字、图表的局部复合截图冒充原生重构。
- 只有在目标应用中实际打开并检查后，才能声称已通过 PowerPoint、WPS 或其他应用验证。
- 仓库当前没有自动化测试、持续集成配置或许可证文件。未提供许可证时，不应自行推定代码和文档的使用或再分发权限。

