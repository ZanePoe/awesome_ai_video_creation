# 2026-12-16 收录 Viral Shorts Kit
- 来源:<https://x.com/KeWai386772/status/2133038910322389141>
- 项目:<https://github.com/flowith-ai/viral-shorts-kit>
- 展示页:<https://flowith-ai.github.io/viral-shorts-kit/>
- 分类:Agent Skills、MCP 与剪辑工具(skills_mcp),scope core
- 定位:Flowith 开源的 5 种无脸 Shorts 格式 Agent Skill 包(SKILL.md + 提示词 + 渲染代码)
- 许可:MIT(代码)+ CC BY 4.0(提示词/剧本文本/示例成片)+ 第三方资产各自许可
- 证据提交:`3081992ccfc90f48897dc96d7348032b6d010997`

## 五种格式
- 01 Map facts:双城或地理问题 → 40–75s 卫星地图解说;纯代码 + NASA/Natural Earth,3D 地球运镜(dive/follow/orbit/top/pullback)与 CPU 渲染,15/09 画幅示例。
- 02 3D why stories:日常“为什么” → 45–60s Blender 卡通解释。
- 03 2D history stories:历史人物 → 60–90s 带来源的插图真实故事。
- 04 AI fruit drama:一句剧情 → 约 60s 拟人水果反转短剧。
- 05 Ball escape:标题/配色/旋律/种子 → 51s 纯代码物理节奏循环短片。
- 安装:`npx skills add flowith-ai/viral-shorts-kit`;也可手工 `python3 make.py` 或使用 Flowith 社区模板。

## 成本与依赖
- Map facts、3D why stories、Ball escape 纯代码渲染,无付费模型调用;但新主题默认用在线 Edge TTS 配音,商用前需核对 Edge 条款,也可 `--plan` 后用 Flowith Seed Audio 1.5 录音 `--take`。
- History story 约 5,548 credits/双语集;Fruit drama 约 4,930 credits(Magi-2)或 34,270 credits(Seedance 2.5);1 credit=$0.001,经 Flowith 登录调用付费图像/视频/语音模型,默认先展示价格,Agent 自身消耗另计。
- 手工运行需 Linux + Python 3.11–3.13、FFmpeg libx264/ffprobe;3d-story 另需 Blender。
- Skill 目录含字体/地图/Blender 场景/音频;Flowith 技能上传上限 4MB,目前只覆盖 fruit-drama 与 history-story。

## 边界
- **不是一键成片服务**:交付为 Agent Skill、提示词与渲染代码;完整片仍需模型调用、渲染与人工事实核查。
- **播放量不等于可复现结果**:X 帖称地图视频 6100 万播放;README 引用的是 GeoGlobeTales 1.1B views/120 Shorts、Zelva、vidIQ 与媒体报道等第三方公开数据,作者声明无关联、不保证播放量。仓库 2026-12-15 创建,当前 0 stars/0 forks/8 commits(30d、90d),非常新。
- 示例片由 Codex(GPT-6.3 Astra)在 Flowith 画布从单条 brief 生成,是作者演示而非独立基准。
- 事实必须自行核查并保留来源;发布时按平台要求标注 AI 生成,保留原创角色,不得把示例归为被引用频道作品。
- **许可文本需按文件核对**:根 LICENSE 与各 skill LICENSE 为 MIT,但根 LICENSE 写“仅代码”并列出 `scripts//motion/*.html/package.json`,与当前目录布局不完全对应;LICENSE-CONTENT 将 `skills/*` 的 prompts、剧本文本、character sheets/story notes 与示例成片/图片定为 CC BY 4.0(需署名 Viral Shorts Kit by Flowith)。NASA/USGS 卫星图与 Natural Earth 为公有领域;字体 SIL OFL;Seed Audio 合成样例、Flowith/模型服务与生成内容另计。
- 未安装、未实跑。

## 顺带修正:Explainer Video 仓库更名
- 本次 `refresh_metrics.py` 发现 `kaomei/explainer-video` 已由 GitHub 重定向/规范化为 `doorlessai/explainer-video`;旧条目导致 build 的 canonical 校验失败。
- 已把 `data/projects.json` 的 repo、全部 evidence 与 LICENSE 链接及四语 `entries.json` key 改为 `doorlessai/explainer-video`;重新 refresh 后通过。该仓库指标已更新为 1,926 stars / 266 forks,未改动功能边界与证据提交 `0312113a...`。

## 校验
- `python scripts/refresh_metrics.py` -> 157/157 仓库(1 个消失仓库沿用旧快照:genmoai/mochi)。
- `python scripts/build.py` -> 16 个生成文件、157 个项目、5 语。
- `python -m unittest discover -s tests` -> Ran 22 tests, OK。
- `python scripts/build.py --check` -> 16 个文件一致。
