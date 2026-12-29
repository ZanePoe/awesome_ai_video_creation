# 2026-12-04 收录 PrevisWorld

来源：[用户提供的帖子](https://x.com/sanbuphy/status/2128612723478946241)（2026-12-03，@sanbuphy「Sanbu 散步」），介绍阿里 Qwen 团队与 HappyHorse 团队联合开源的 Agentic 视频生成基准；卡片与短链指向 <https://github.com/PrevisWorld/PrevisWorld>。本合集 129 → 130 个项目。

- 项目：<https://github.com/PrevisWorld/PrevisWorld>
- 分类：评测、研究与外部索引
- 定位：用可编辑 Blender 场景做分层 3D 预演，把 coding agent 的 3D 编排与视频模型的条件生成拆开评测
- 许可：数据集 CC BY-NC 4.0；代码未单独声明（`tools/harbor` 为 MIT）

## 构成与评测

- 205 个独立任务、615 个 L1–L3 版本：T2C 105/315、I2C 50/150、V2C 50/150；任务 ID 为 `previsworld_<modality>_<level>_<number>`。
- 三个预演层级：L1 Blockout（最小功能几何、布局、全局轨迹、遮挡、支撑与机位）、L2 Structured（任务相关部件与关节、姿态、协同运动、接触与状态变化）、L3 Detailed（可辨识轮廓、局部几何、精细接触与动作）。同一任务在三层保持同一创意目标。
- 三阶段评测：proxy 构建（checkpoint/rubric，0–1）、proxy 转视频（V2V，11 维、1–5 分、0.5 档）、成片（V1–V7，1–5 分），可选原图/原片保真（S1–S5，记为 R1–R5）。仓库称含 22,252 个 checkpoint 与 9,352 条 rubric。
- 数据只含评测文本与公开源 URL 索引，不含原视频/音频；需按 `data/SOURCES.md` 用 yt-dlp 等下载 50 段 V2C 片段与 62 张有序 I2C 参考图，再用 `tools/prepare_inputs.py` 按记录的裁剪、变速与抽帧规则重建。Hugging Face 数据集为计划中的额外发布位置。
- 运行环境分两条：基础评测 Linux、Python 3.11+、FFmpeg/FFprobe 4.4+；Harbor/Blender 路线为 Blender 4.5.3 LTS、Harbor 0.23.0、Python 3.12+、Docker 与 NVIDIA GPU。无密钥时只能跑 `make_demo.py` + `clay-eval --dry-run` 的本地证据预览，评分要配三套外部 judge API（`CLAY_JUDGE_*`、`JUDGE_*`、`EVAL_*`），本地图像与视频证据会发给 judge。

## 帖子说法与仓库核对

- 帖子「205 个独立任务、615 个不同粒度的任务版本、8 个 Coding Agent 和 6 个视频生成模型」与 README L23、L86 及 arXiv 摘要一致。
- 帖子「3D 白模做得越精细，最终生成的视频不一定越真实」：README 与 arXiv 摘要只说明三个层级会与上游 3D 构建、跨模态提示、下游条件共同作用，未给出该结论的数值；本次未复现实验，条目把它写成帖子说法而非已核验结论。
- 帖子把它称为「Benchmark」，仓库确实同时提供任务定义、评测器与 Harbor 集成，不只是论文代码。

## 许可与数据权利

根目录没有 `LICENSE`。README 的「Notice and License」声明数据集为 **CC BY-NC 4.0**，仅限非商业学术研究与模型评测；仓库不包含、不复制、不分发原视频及音轨，原内容版权归各权利人，发布不授予衍生权；使用源素材需自行遵守 YouTube、Bilibili、Wikimedia 等平台条款、素材许可与肖像/个人信息法规。`tools/harbor/LICENSE` 为 MIT（BlenderWorld contributors），其余评测代码未单独声明许可——不能把数据集许可推定为代码许可或商用授权。Blender（GPL）、Harbor、RewardKit 与 judge 模型 API 各自条款另计。

## 校验

`python scripts/refresh_metrics.py` → 130/130；`python scripts/build.py` → 16 个生成文件、130 个项目、5 语；`python -m unittest discover -s tests` → Ran 22 tests, OK；`python scripts/build.py --check` → 16 个文件一致。四语 `locales/{en,es,hi,fr}/entries.json` 同步补齐 1 条 `name`/`description`/`boundary`/`license_label`/`license_note`；指标快照 `2026-12-04T11:05:39+00:00`（89 stars、4 forks、90 天 3 次提交，License caution 标记来自 `custom` 许可状态）。
