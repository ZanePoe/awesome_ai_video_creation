# 2026-12-24 更新 Viral Shorts Kit（history-story 改版与 3d-story 细节）

- 帖子:<https://x.com/laobaishare/status/2136006484270215571>
  - 帖子称 3D 科普短片 45–60 秒，丢一个「为什么」给 Claude，写稿/搭场景/配音/上字幕一路做完，Blender 渲染、无需另买视频模型额度，`npx skills add flowith-ai/viral-shorts-kit`，本机需 Blender、FFmpeg、Python。
- 项目:<https://github.com/flowith-ai/viral-shorts-kit>
- 分类:Agent Skills、MCP 与剪辑工具(`skills_mcp`)/core
- 旧条目证据:`3081992ccfc90f48897dc96d7348032b6d010997`(2026-12-16,见 `record/2026-12-16-收录ViralShortsKit.md`)
- 新证据提交:`6187e888039748cf07ae586b9dc523b6e780a214`(2026-12-17,领先 2 个提交)
- 许可未变:代码 MIT、prompts/剧本文本/示例成片 CC BY 4.0、字体/地图/声音等第三方另计

## 新提交核验
1. `a26de76d`(2026-12-16)：History story 改为「代码分层动画」而非视频模型——每个场景一张图，由 Nano Banana 3 拆层后用代码动画；双语 14–16 场景成片约 **2,700 credits**（原约 5,548），21 场景示例成片约 **3,200 credits**；转弯/行走不在该方法能力内。README 第 22/55/62/71 行均已更新，旧条目中的 5,548 credits 与「视频模型」口径已过时。
2. `6187e888`(2026-12-17)：展示页增加粘贴 X 帖子链接打开对应格式。

## 3d-story 专项核验（`skills/3d-story/SKILL.md`）
- 定位：45–60 秒竖屏 Blender 故事（Pip，橘子乘客），含可编辑机舱、剖面场景、双语（英/中）旁白、逐词同步字幕、迷你道具构建器和解码视频检查；不是按其他卡通逐帧复刻。
- 依赖：Blender 5.3（Cycles）、FFmpeg/ffprobe（libx264、ebur128）、Python 3.11+ 与 NumPy；新旁白需 `pip install -r assets/requirements.txt`；无付费视频/图像模型，但新台词默认在线 Edge TTS，更好音色可在 Flowith 用 Seed Audio 1.5 生成（41 秒约 160 credits，作者口径）。
- 新主题：`SKILL.md` 要求 Agent 自己核对一手资料并写 `plan.json`，校验器只查结构不查事实；无 Agent 会话时可配置可信 `PIP_WRITER` 研究 CLI（外部 provider 费用另计）；没有 writer 或已批准 plan 时在生成前停止。需人工检查事实、按 `story.json` 保留来源、看 `*-qc.json` 与 `*-shots.jpg` 抽帧。
- 帖子“写稿、搭场景、配音、上字幕一路做完”对应上述能力，但依赖 Agent + 本地 Blender/FFmpeg/Python 环境，配音可用默认 Edge TTS；并非全自动无人工把关。

## 其他边界
- Flowith 社区模板“一键免安装”仍为作者托管入口（带 UTM 链接），与开源本地包并存；Flowith 技能上传上限 4MB 仍仅覆盖 fruit-drama 与 history-story。
- Map facts 现可逐场景设 `move/zoom/pitch/heading` 控制 3D 地球运镜；示例为旧运镜。
- 其余三种格式、成本、许可、播放量来源声明与旧条目一致；播放量为第三方公开数据口径，作者不保证播放量。
- 仓库 2026-12-15 创建，2026-12-24 刷新时约 16 stars/2 forks；未安装、未实跑。

## 校验
`python scripts/refresh_metrics.py`、`python scripts/build.py`、`python -m unittest discover -s tests -v`、`python scripts/build.py --check`；四语 `locales/{en,es,fr,hi}/entries.json` 同步更新 description/boundary。
