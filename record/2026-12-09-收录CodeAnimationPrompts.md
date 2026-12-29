# 2026-12-09 收录 Code Animation Prompts

- 项目:<https://github.com/XiaoyeCodes/code-animation-prompts>
- 来源:<https://x.com/CY160909/status/2130526804960272433>
- 分类:Agent Skills、MCP 与剪辑工具(`skills_mcp`),core
- 定位:341 种代码动画风格提示词 + 196 张参考静帧 + 离线挑选器,封装为 Claude Code/Codex Skill
- 许可:混合来源,免费分享,禁止付费打包销售;GitHub 识别 NOASSERTION
- 证据提交:`2e6396abb45c2d183e91bc5a6583597411860217`

## 收录理由

仓库把一份 341 条风格的素材包整理成可安装 Skill:每条形色/运动/构图提示词、196 张参考静帧、145 条纯文字参考、离线 HTML 挑选器、按编号/关键词检索的 `styles.py`,以及把带 `window.renderAt(t)` 的 HTML 逐帧导出 MP4 的 `render_video.py`。Skill 让 Agent 先按编号或气质选型,再写可编辑 HTML/Canvas/SVG/Three.js 动画,最后本地渲染并验收。B6 是独立示例,不计入 341。

归入 Skills 而非 code-motion 引擎:交付物是风格库、挑选器、检索/渲染脚本与 Agent 流程,不是独立的视频编辑器或渲染器。

## 边界与风险

- Skill 只给风格与流程,视频仍由 Claude Code/Codex 写代码并本地渲染;查风格免费无 API key,助手用量另计。
- 341 条中 196 条有静帧、145 条仅文字;静帧只表示视觉方向,成片取决于内容、实现与渲染。
- HTML→MP4 工具需 Playwright + Chromium + FFmpeg;页面必须提供 `window.renderAt(t)` 并在 `?export=1` 关闭实时循环,不是通用录屏器,原始示例需先适配。
- 98 条奥斯卡影片风格与第三方库来自原素材;模型名只是来源记录,不代表验证或背书;影片风格、商标与参考图权利需自行核对。
- **许可**:原素材可免费使用与转分享,但禁止包装成付费课程、付费 skills 或其他收费内容出售;Lemo-Opuscar、mg-styles-15、code-video 三部分保留各自 MIT;整个混合合集不统一标 MIT,GitHub 识别 NOASSERTION。

## 指标

1,836 stars、359 forks、30 天 0 次提交、90 天 8 次提交,最后提交 2026-11-05;维护分 55.6。

## 校验

`python scripts/refresh_metrics.py` → 144/144;`python scripts/build.py` → 16 个生成文件、144 个项目、5 语;`python -m unittest discover -s tests` → Ran 22 tests, OK;`python scripts/build.py --check` → 16 个文件一致。四语 `locales/{en,es,hi,fr}/entries.json` 已同步。
