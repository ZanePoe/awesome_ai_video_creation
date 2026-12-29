# 2026-12-08 收录 Claude Animation Base

来源：[用户提供的帖子](https://x.com/Pluvio9yte/status/2114717699549126739)（2026-10-26，@Pluvio9yte「雪踏乌云」），称试了二十多款代码做视频的 Skills，筛出三个；第 1 个为 ClaudeAnimationBase，指向 <https://github.com/JohnHeibel/ClaudeAnimationBase>。本合集 135 → 136 个项目。

帖子另两个项目已在合集内，本次不重复添加：

- `mg-styles-15`（`Vincentwei1021/mg-styles-15`）→ `code_motion`
- `video-shotcraft`（`Vincentwei1021/video-shotcraft`）→ `skills_mcp`

## 构成

仓库只有 `README.md`、`ANIMATION_GUIDE.md`、p5.js 源码、`render.mjs`、`studio.html`、模型表与 package 配置，没有打包成 Skill：

- `src/clawd.js`：Clawd 的视图、31 种情绪、眼睛/嘴/帽子/emote/舞蹈。
- `src/core.js`：p5.brush 绘画、时序、运动辅助、镜头、灯光与纸纹。
- `src/timeline.js`：镜头、循环与 brush-wipe 转场；`src/config.js` 管时长与节奏。
- `src/scenes/`：用户视频入口，`demo.js` 是 11 秒示例。
- `ANIMATION_GUIDE.md`：手绘、生动、一体三条目标与完整 API；要求 brush 笔触、平涂、12fps boil 线稿、禁止 3D 投影与文字，Clawd 用绘制的关键视图转身。
- `render.mjs`：headless Chrome 渲染 contact sheets、frame strips、crops、stills 与 MP4；`studio.html` 可在 Chrome 里拖动时间轴。

工作流：clone → 在 Claude Code 或任意 coding agent 里说「读 ANIMATION_GUIDE，做一段 15 秒 Clawd 抓蝴蝶」→ 模型先分镜、逐镜构建、渲染 contact sheet 自检，最后写 `out/video.mp4`。

## 帖子说法与仓库核对

- 「ClaudeAnimationBase，2k star」：收录时 3,525 stars、340 forks；仓库确实是给 Claude 系 coding agent 用的手绘动画起步包。
- 「出来的效果都是卡通动漫风，视频连贯性好」：仓库的核心媒介就是 p5.brush 手绘卡通、平涂与 boil 线稿；连贯性由 `timeline.js` 的镜头/转场与指南规则约束，但仍是作者模板与提示词的结果，不是自动保证。
- 「效果最好」：发帖人主观，未做独立横评；本次未运行、未对比三个项目。
- 帖子未提：无独显时水彩填充很慢（按秒/帧），官方建议换成其它填充；Linux headless 的 `--no-sandbox`、`--soft-gl`、`--gpu-angle` 参数；仓库最后提交 2026-09-24，近 30 天 0 提交。

## 边界

- 需要 Node.js、Chrome 与 ffmpeg；渲染走 headless Chrome + WebGL，不是生成模型。
- starter kit 不等于 Skill：没有 `SKILL.md` 或 MCP；需要 coding agent 按指南写场景，模型能力与提示质量决定结果。
- 风格与资产偏卡通水彩 Clawd，写实品牌、真人或复杂 3D 需求不适用；可替换角色，但需自己维护一致性。
- p5.js、p5.brush、puppeteer-core、Chrome 与 ffmpeg 各自许可；生成视频、角色设计与音乐的权利需自行核验。

功能判断固定到默认分支提交 `0ac8bf2b31942376cb6b8c4074715595d512acd2`（2026-09-24）的 README、`ANIMATION_GUIDE.md`、`package.json` 与目录树；未安装 Node/Chrome、未渲染示例。

## 校验

`python scripts/refresh_metrics.py` → 136/136；`python scripts/build.py` → 16 个生成文件、136 个项目、5 语；`python -m unittest discover -s tests` → Ran 22 tests, OK；`python scripts/build.py --check` → 16 个文件一致。四语 `locales/{en,es,hi,fr}/entries.json` 同步补齐 1 条 `name`/`description`/`boundary`/`license_label`/`license_note`；指标快照 `2026-12-07T16:22:54+00:00`（3,525 stars、340 forks、90 天 15 次提交）。
