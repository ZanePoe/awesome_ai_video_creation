# 2026-12-14 更新 Explainer Video
- 来源:<https://x.com/xqliu/status/2132302055075381605>
- 项目:<https://github.com/kaomei/explainer-video>
- 既有位置:本合集 `skills_mcp`(2026-12-08 收录)
- 本次:按当前 README 更新模板数、能力与指标
- 证据提交:`0312113a3e493759404004f587571ff23268267a`

## 与旧条目的差异
- 模板:**100 → 132**。其中 100+ 是 Vox、Kurzgesagt、Fern、3Blue1Brown 等 YouTube 频道风格,另 32 个面向 SaaS 3D 发布、CLI 演示与 Shorts。
- 仓库新增 MCP/Studio 相关目录(`core/mcp`、`mcp_config.json`),但 README 主叙事仍是 Agent Skill + 本地 CLI;条目分类保持 `skills_mcp`。
- 指标:2026-12-08 快照 291 stars → 当前 433 stars / 66 forks / 36 commits(90d);帖子写 410 stars。
- 证据全部改用当前提交;旧提交 `dde4483` 的 100 模板证据废止。

## 不变的能力与边界
- 一句 prompt 选风格,输出 1080p MP4,含配音、字幕、程序化 Foley 与 -14 LUFS 混音。
- 所有 132 个模板支持 16:9 与 9:16;readcheck 做文字越界/碰撞、空帧/冻结检查。
- 需要 Node.js/npm、本地 Chromium(playwright-core)、FFmpeg、Python 3 音频脚本;edge-tts 需联网,离线回退仅 macOS `say`。
- `$0` 指不烧图像/视频 API,不是免费机器渲染时间;模板是确定性代码场景,不是任意 3D 资产或实拍生成。
- readcheck 不保证事实、数据或品牌合规;MIT 覆盖代码与模板,字体、音乐、第三方依赖与生成内容中的商标/事实另计。
- 未安装、未实跑。

## 校验
- `python scripts/refresh_metrics.py` → 155/155 仓库(2 个消失仓库沿用旧快照:genmoai/mochi、openfilm/openfilm)。
- `python scripts/build.py` → 16 个生成文件、155 个项目、5 语。
- `python -m unittest discover -s tests` → Ran 22 tests, OK。
- `python scripts/build.py --check` → 16 个文件一致。
