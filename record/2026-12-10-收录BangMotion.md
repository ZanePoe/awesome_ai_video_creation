# 2026-12-10 收录 Bang Motion
- 来源:<https://x.com/CY160909/status/2130498670302838784>
- 项目:<https://github.com/bangtutorial/bang-motion>
- 分类:Agent Skills、MCP 与剪辑工具(skills_mcp)
- 定位:面向 coding agent 的浏览器动效 Skill/Claude Code 插件,输出单个 index.html,按视频而非幻灯片组织镜头
- 许可:MIT(© 2026 Bang Tutorial)
- 证据提交:`c1aa65e921c970d858705fcb4a53a8294d1a4131`

## 分类理由
按既有口径,Agent 调用的 Skill/插件归 `skills_mcp`,不因底层用 GSAP/Three.js/HTML 改归 `code_motion`。它不是通用渲染框架,交付的是动效设计规则、starter 与校验脚本。

## 功能摘要
- 支持开场/宣传片/产品演示/动态文字/bumper/6 类讲解片;交付一个 `index.html`,自动播放、循环,`?debug=1` 可拖时间轴。
- 先出风格 brief:3 个概念候选、推荐、结构指纹与带来源的色板,用户确认后才写代码。
- 规则针对“像 PPT”:连续世界、主体持续、真实运镜、背景不停、文字活在场景内、转场有深度、手机 1080 宽不小于 30 px。
- 菜单:10 种风格、19 种 opener 概念、6 种 explainer starter；提供 `references/`、`assets/`、`scripts/`。
- 可选抽帧校验 `snap.mjs`、逐帧导出 MP4 `export-frames.mjs`、浏览器内 VO 停顿检测、After Effects + Higgsfield MCP bridge。
- 支持 Claude Code 插件、Codex/Gemini CLI/Cursor/普通 chat 手动安装。

## 重要边界
- **默认不是视频文件**:交付物是 `index.html`;MP4 需额外 Node + puppeteer + ffmpeg 抽帧导出。
- **观看依赖联网**:GSAP 与字体从 CDN 加载,离线播放不保证;无 `npm install` 也能观看,但导出与自动校验需 Node 依赖。
- Skill 本身不生成图片/视频;需可选图像/视频 MCP。AE 构建需 After Effects 与 Higgsfield MCP bridge。
- 10 风格/19 概念/6 explainer 是作者菜单;画廊使用虚构品牌与 GPT Image 2.5 生成素材,未做独立成片测试。
- 同名插件与手动 skills 目录只能装一份,否则冲突。
- MIT 仅覆盖代码;画廊图片、虚构品牌素材、字体/CDN、GSAP、视频片段与生成媒体各自条款。

## 校验
- `python scripts/refresh_metrics.py` → 153/153 仓库(1 个消失仓库沿用旧快照:genmoai/mochi)。
- `python scripts/build.py` → 16 个生成文件、153 个项目、5 语。
- `python -m unittest discover -s tests` → Ran 22 tests, OK。
- `python scripts/build.py --check` → 16 个文件一致。
