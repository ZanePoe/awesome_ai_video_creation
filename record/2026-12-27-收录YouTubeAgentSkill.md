# 2026-12-27 收录 YouTube Agent Skill

- 项目：<https://github.com/Jakeschincariol/youtube-agent-skill>
- 来源帖：<https://x.com/EeAkkzdtv/status/2137045177172955586>（“YouTube 内容运营拆成 11 个可复用 AI Skills，21 种开头钩子公式，MIT 开源”）
- 分类：Agent Skills、MCP 与剪辑工具（`skills_mcp`），`scope: core`
- 固定证据提交：`a2feb2104981a375ffd4f87ee04f4f5344ac43c6`
- 许可：MIT（Copyright (c) 2026 Jake Schincariol）

## 核验结论

帖子核心属实：仓库是 11 个 Claude Skills + 6 个零依赖 Python 3 工具（README 称无注册、无 API Key）。`/yt-script` 按 21 条开头钩子公式写 5 个 hook 候选并用 `hookscore.py` 打分、再出带 `[ON SCREEN]` 节拍的完整口播脚本与 150 wpm 时长估算；`/yt-package` 把标题与缩略图当一对做截断/重复/空泛检查（`title.py`）；`/yt-edit` 用 `deadair.py` 从 SRT/VTT/Whisper JSON 转写输出剪辑决策表（死气、filler、重说，带时间码，不碰媒体）；`/yt-retention` 读 YouTube Studio 观众留存导出 CSV，用 `retention.py` 给 hook leak（前 30 秒流失 <25% 为健康）、cliff 与 slide；`/yt-shorts` 从长视频挖 20–55 秒自洽 Shorts 并为每条写新首句与循环点；`/yt-viral` 用 `swipe.py` 按相对各自频道中位数的倍数排序垂类爆款（需每频道 ≥4 条，仅公开列表）。其余为 `/yt-seo`、`/yt-chapters`（`chapters.py`）、`/yt-comment`、`/yt-plan`、`/yt-audit`。全包读 `~/.claude/youtube/voice.md` 声音档案，输出停在复制块并问 `ship it, or change it?`，从不发布。README 实测口径：11 Skills、6 工具零依赖；hooks.json 实际 21 条公式；核验时 GitHub API 为 11,961 stars / 3,100 forks、MIT，帖中“1.18 万 Star”与之一致。

## 边界

- 不是发布器/自动剪辑/代运营：所有技能只写、用户自己上传发布，不登录账号、不抓取非公开数据；`yt-edit` 只给剪辑决策表不改媒体（含长静音演示时 40% 语音删减的时长估算会失真须对照素材）；`yt-retention` 需用户自己从 Studio 导出留存 CSV；`yt-viral` 只读公开列表且输入 `collected.json` 须自行以 `yt-dlp --flat-playlist`、公开页或手工清单收集；`yt-shorts` 选段是转写启发式需人工复核。
- 不是爆款预测工具：`hookscore.py` 是启发式，作者在 5 个频道 top-8/bottom-8 共 74 条真实短视频 hooks 上校准，能区分故意做差的 hook 与真实 hook，但在同一创作者自身命中与未命中之间几乎没有区分，低分只提示复查、高分不是承诺；公式分类只针对标题文字，不是爆款归因。
- 宿主依赖：Claude Code / 插件市场（`.claude-plugin/marketplace.json`，插件名 `youtube-agent`）或支持 Agent Skills 的宿主；没有 Claude Code 时把单个 `SKILL.md` 当模式粘贴可用，但失去 6 个 Python 工具（`yt-script`、`yt-retention`、`yt-edit` 的主要价值）；工具需本机 Python 3。未安装、未实跑，也未逐项验证 11 个技能实际输出质量。
- README 要求技能不得编造数字、结果或来源，缺数据须询问；YouTube 平台规则、创作者视频与声音档案、以及 yt-dlp 等第三方工具的许可与条款由使用者核验。
- 许可：根 `LICENSE` 为 MIT，`plugin.json` 亦声明 MIT；仓库不含第三方依赖（6 个工具仅用 Python 3 标准库）；用户视频、`voice.md`、YouTube 数据/规则与可选外部工具另计。

## 校验

`python scripts/refresh_metrics.py`、`python scripts/build.py`、`python -m unittest discover -s tests -v`、`python scripts/build.py --check`（结果见提交说明）；四语 `locales/{en,es,fr,hi}/entries.json` 同步补齐 `description`/`boundary`/`license_label`/`license_note`。
