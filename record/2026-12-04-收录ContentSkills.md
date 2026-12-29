# 2026-12-04 收录 ContentSkills

来源：[用户提供的帖子](https://x.com/CY160909/status/2128428496955330623)（2026-12-03，@CY160909「Shlcy」），「100 多种视觉主题和特效，让 AI 也能制作专业的动态视频」。帖子卡片与短链指向 <https://github.com/blotato/contentskills>。

- 项目：<https://github.com/blotato/contentskills>
- 分类：Agent Skills、MCP 与剪辑工具
- 定位：给 Claude Code、Codex、Cursor、Gemini CLI 等 coding agent 的竖屏内容技能集，含分镜审批、竖屏剪辑与渲染、本地配音与转录、17 套主题与特效库、质检，以及写作、发布技能
- 许可：MIT（版权 2026 Blotato）；第三方文件、模型与成片权利另计

## 仓库构成

`skills/` 下每个技能一个目录（`make-video`、`quality-check`、`setup`、`generate`、`personal-brand-os`、`collage`、`content-coach`、`brand-brief`、`post-writer`、`post-grader`、`viral-hooks`、`repurpose`、`post-scheduler`，共 13 个 `SKILL.md`），同一目录也链接为 `.claude/skills`；根目录另有 `.claude-plugin/`、`.grok-plugin/` 与 `plugin.json`，分别对应 Claude Code、Grok 与 Codex 的插件清单。`AGENTS.md` 是给所有宿主 Agent 的说明，`CLAUDE.md`、`GEMINI.md` 只做导入。

`pipeline/` 是 Node + Python 引擎（切、转录、找人脸、配音、渲染、合成、检查、单段修补、撤销），`library/` 放主题、特效、字幕、图表、Three.js 3D、Lottie、应用界面、合成音效与本地小模型（YuNet 人脸、PP-HumanSeg 抠像），`dashboard/` 是本地 Web 界面，`templates/` 为可复用结构，`examples/` 与 `gallery/` 为作者样片（Git LFS 占位，`npm run setup` 拉取真实文件）。

使用流程：向 Agent 描述需求 → 收到 storyboard 链接逐场景批准 → 渲染 → 在 review 页面暂停并输入修改 → 完成后下载；默认语音（Kokoro）与转录（Whisper）在本地跑，付费的 ElevenLabs 声音、kie.ai 生成片段与 Blotato 发布都会先询问。

归入 Skills 而非工作台：主交付是宿主 Agent 的技能、确定性管线与检查闸门，dashboard 是本地配套界面而非独立 NLE；与 Agent Video Toolkit、Video Shotcraft 同类。

## 帖子说法与仓库核对

- 帖子写「100 多种视觉主题和特效」，README 顶部展示图副标题是「100 looks from one take」：100 指主题、特效、滤镜、字幕、文字、3D、图表、应用界面与转场组合出的成片外观，不是 100 套主题。
- README 主题表列出 **17 套**主题（modern、tech、collage、minimal、gta6、editorial、glass、fashion、futuristic、comic、lifestyle、historical、grunge、horror、lines-of-light、psychedelic、chalkboard），但同一 README 的项目结构注释仍写「15 themes」，两处口径不一致；条目按表格记 17。
- 帖子举的例子（文字在人物身后裂开、穿过一排播放中的视频、悬浮玻璃窗口与动态图表、GTA6 海报）分别对应 `text_behind_slice`、`reel_flythrough`、`spatial-windows` 与 `gta6_poster` 等特效或主题，README 特效表有 33 行高亮条目，其余特效按主题目录分发。

## 成本与边界

- 需要 Node.js 22+、FFmpeg、uv；`npm run setup` 向 `.tools/` 下载约 1.5 GB 的本地语音与转录模型、无头浏览器和示例素材，完整安装约 2.5 GB，Lite 约 1 GB 且不含自带素材的剪辑与自录人声路径。
- 免费默认路径之外，AI 生成片段走 kie.ai（付费），发布走 Blotato，ElevenLabs 声音为可选付费服务。
- 分析 Instagram 参考片通常需要登录；README 建议改用本地保存的视频文件。参考片只取颜色、字体、字幕与节奏，不复用他人图形与文案。
- 渲染前必须批准 storyboard；成片会检查文字是否压脸、是否被平台按钮遮挡、响度与冻结/黑帧。

功能判断固定到默认分支提交 `e3e234cd48cd545a96ed61061bcf9731d7d590b7`（2026-12-03）的 README、`docs/GUIDE.md`、`THIRD_PARTY_NOTICES.md` 与目录树，未安装、未实机渲染。

## 许可

仓库根 `LICENSE` 为 MIT（Copyright 2026 Blotato）。`THIRD_PARTY_NOTICES.md` 记录 D3 7.9.2、three.js 0.160.1、lottie-web 5.12.2、YuNet、PP-HumanSeg、各字体与改写自他人的着色器转场，各自保留许可；`npm run setup` 另外下载 Kokoro、Whisper、无头 Chrome 与 Python 依赖，适用各自许可。音效全部由项目代码合成，不含音乐。`gallery/` 与 `examples/` 是作者出镜样片，代码许可不授予肖像或声音使用权；`library/ui/` 的应用界面与产品名归各自所有者。

## 校验

本合集 127 → 128 个项目。`python scripts/refresh_metrics.py` → 128/128；`python scripts/build.py` → 16 个生成文件、128 个项目、5 语；`python -m unittest discover -s tests` → Ran 22 tests, OK；`python scripts/build.py --check` → 16 个文件一致。四语 `locales/{en,es,hi,fr}/entries.json` 同步补齐 1 条 `description`/`boundary`/`license_label`/`license_note`；指标快照 `2026-12-04T07:18:38+00:00`（488 stars、90 天 40 次提交）。
