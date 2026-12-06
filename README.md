# AI-KEPU

计算数学与人工智能方向的严谨科普视频技能：从文献锚点、纪录片口播、分镜与出处清单，到可核验画面、配音、字幕、学术审核与版本迭代。

这不是仿真人短剧或纯娱乐漫剧技能。专业分镜方法可以借鉴，但科学表述和出处要求以本技能为准。

## 里面有什么

- `SKILL.md`：完整流程与硬约束，可直接作为 Agent skill 使用
- `references/academic-checklist.md`：成片前学术审核表
- `references/source-list-template.md`：镜头出处清单模板
- `references/storyboard-template.md`：分镜块模板
- `references/production-notes-template.md`：制作说明模板

## 怎么用

1. 把本仓库（或至少 `SKILL.md` 与 `references/`）放到你的技能目录中。
2. 开始一个新的科普视频题目时加载本技能，按 `SKILL.md` 的步骤执行。
3. 写分镜、出处清单和制作说明时，复制 `references/` 里的模板，不要沿用上一个项目的内容。

## 默认成片规格

- 横屏 16:9，1920×1080，25 fps
- H.264（yuv420p）+ AAC
- 纪录片旁白；烧入中文字幕，并保留可单独分发的字幕文件
- 默认无背景音乐、无无关水印；需署名的素材在片尾列出
