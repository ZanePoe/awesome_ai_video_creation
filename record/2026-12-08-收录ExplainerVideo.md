# 2026-12-08 收录 Explainer Video

- 项目:<https://github.com/kaomei/explainer-video>
- 来源:<https://x.com/CrazyKaomei/status/2129874052408037619>
- 分类:Agent Skills、MCP 与剪辑工具(`skills_mcp`),core
- 定位:把选题变成 1080p 纯代码生成的解说/发布片 Agent Skill,100 个 Three.js/WebGL/Canvas 模板
- 许可:MIT(Copyright 2026 Crazy Mei / @CrazyKaomei)
- 证据提交:`dde4483be8b1276cc06ebeeaae5a454604dfe6f8`

## 收录理由

仓库是给 Claude Code、Codex、Google Antigravity、Cursor 使用的 Skill:`SKILL.md` 定义五步流程(选风格与画幅 → 保留式脚本/分镜 → 写确定性场景 HTML → readcheck QA → 混音与渲染),`styles/` 提供 100 个模板,`core/runtime/` 提供舞台、相机、物理世界、着色器,`core/audio/` 提供 edge-tts 对齐、程序化 Foley 与 -14 LUFS 混音,`core/render/` 用 headless Chromium 逐帧 `seekTo` 再由 FFmpeg 编码 H.264。另有一行 `npx github:kaomei/explainer-video <owner/repo>` 把仓库变成发布片。

归入 Skills 而非 code-motion 库:交付形态是宿主 Agent 调用的技能、模板与确定性渲染脚本,不是独立编辑器或生成模型。

## 边界与风险

- 需要 Node.js/npm、本地 Chromium(`playwright-core`)、FFmpeg 与 Python 3 音频脚本。
- 不烧图像/视频 API,但 edge-tts 神经配音需联网;离线回退只有 macOS `say`,Windows/Linux 离线配音不保证。`$0` 指 API 账单,机器渲染时间仍计。
- 100 个模板是确定性代码场景,不是任意 3D 资产或实拍生成;`readcheck` 只查文字越界/碰撞、空帧与冻结,不保证事实、数据或品牌合规。
- 作者称普通笔记本可本地 1080p 渲染,未独立复现;样片与风格为作者资产,MIT 覆盖代码与模板;字体、音乐、第三方依赖及生成内容中的商标/事实需自行核验。

## 指标

75 stars、18 forks、30/90 天各 23 次提交,最后提交 2026-12-06;维护分 57.5。仓库创建于 2026-12-06,数据样本很短。

## 校验

`python scripts/refresh_metrics.py` → 141/141;`python scripts/build.py` → 16 个生成文件、141 个项目、5 语;`python -m unittest discover -s tests` → Ran 22 tests, OK;`python scripts/build.py --check` → 16 个文件一致。四语 `locales/{en,es,hi,fr}/entries.json` 已同步。
