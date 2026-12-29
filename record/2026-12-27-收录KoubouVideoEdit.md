# 2026-12-27 收录 koubou-video-edit（竖屏口播剪辑 Skill）

- 项目：<https://github.com/lishanglong90/koubou-video-edit>
- 来源帖：<https://x.com/lishanglongmic/status/2136947359368233231>（“第一套开源工具：竖屏口播剪辑 skill，适合抖音、视频号、推特、TikTok 等平台”）
- 分类：Agent Skills、MCP 与剪辑工具（`skills_mcp`），`scope: core`
- 固定证据提交：`b62cc1a6594522e7d8ec23d82d0753d6178ed836`
- 许可：MIT（仓库自写部分）；第三方运行时各按其许可，见下

## 核验结论

帖子核心属实：这是李尚龙一人公司自用工作流开源的竖屏口播剪辑 Skill（`skills/koubou-video-edit/SKILL.md`）+ 一组 Python 脚本。把单人对镜头口播原片做成 1080x1920 竖屏成片（同设置可再出 1920x1080 横屏）：降噪听写逐字带时间、列出一秒以上空档、按人定 KEEP 段拼接并复听对字、双语大字字幕、网页卡片虚化/打码/划线与推镜、真乐器采样配乐并给人声让位、整条 -14 LUFS、竖封面与双语 SRT、交片前自检（坏帧/黑场/定格/响度/破音/音画差）。无 Claude 时脚本可逐条命令自跑（`koubou.py new/listen/cut/align/frames/still/sound/cover/render/check`），脚本模式不上传、不发布。归入 Skills 而非自动剪辑系统：剪哪句、留哪句、画面出什么、字幕断句须由人或 Claude 读听写与抽帧决定，脚本模式由使用者自写 `plan.py` 的 KEEP。

## 边界

- 平台窄：仅 Ubuntu 24.04 x86_64 实测；需 Python 3.12–3.14、带 libass 与 libx264 的 ffmpeg、git、curl 与 Noto Sans CJK SC Bold/Black。首次 setup 联网下载约 630 MB 模型与乐器录音并核对校验和（Python 包另约 470 MB），版本在 `requirements.txt` 写死（numpy 2.5.3、onnxruntime 1.29.0、sherpa-onnx 2.0.4 等）。苹果 M 系与 ARM Linux 只有安装包未实测，苹果 Intel 无对应 onnxruntime 包装不上，Windows 不支持；Python 3.13/3.14 与上传 claude.ai/放进 Claude Code 从头跑一遍均在未测清单。
- 适用面：中文听写为主（夹英文可、整条英文未试），只管单人且脸位须量一次、人走动不跟随；HDR 只提醒不转换须先转 SDR，双音轨只用第一条；固定 30fps H.264+AAC，剪口至多半帧约 17ms 音画差，听写时间戳最多晚 0.2 秒须复核；只试过六分钟成片，配乐混音整条入内存（六分钟约 1.6 GB），两核无显卡机六分钟片约需一刻钟、4K 再慢约三倍。cover 抠图在头发/手边可能有毛刺须放大看。
- 安全与隐私：`plan.py` 与 `score.py` 是直接执行的 Python，他人的须先审阅；脚本装好后可离线运行且关闭 onnxruntime 统计上报（`ORT_DISABLE_TELEMETRY=1`），但让 Claude 剪时听写文本与抽帧会发给 Claude。
- 测试口径：官方 2026-12-26 在 Ubuntu 24.04 两核无显卡机上的安装、全流程 22.6 秒合成片 16 项核对、七种原片与单条真人片测试及 skills-ref 格式校验均为作者自测，测试脚本与测试片未公开，未独立复现。

## 许可

仓库自写的脚本、文档、模板与示例图为 MIT（根 `LICENSE` 与 `skills/koubou-video-edit/LICENSE` 各一份）。运行时第三方不打包于仓库外获取、均按各自许可（见 `THIRD_PARTY.md`，作者 2026-12-26 整理）：封面 ISNet 代码 Apache-2.0 但权重无单独许可，其 DIS5K 训练集仅限非商业研究教学，商用可用性未明（可 `--no-cover` 跳过）；ffmpeg 须用带 GPL 部分的构建（libx264/hqdn3d，GPL-2.0+），脚本仅外部调用未打包，若打包分发须按 GPL；SenseVoiceSmall（可选对照听写）为 FunASR 模型协议 1.1，可商用须注明出处并保留模型名；DeepFilterNet 代码与权重 MIT 或 Apache-2.0、Silero VAD MIT、Paraformer Apache-2.0、VSCO 2 CE 乐器录音 CC0 1.0，Python 包与 Noto Sans CJK SC 字体各按其许可。未安装、未实跑。

## 校验

`python scripts/refresh_metrics.py`、`python scripts/build.py`、`python -m unittest discover -s tests -v`、`python scripts/build.py --check`（结果见提交说明）；四语 `locales/{en,es,fr,hi}/entries.json` 同步补齐 `description`/`boundary`/`license_label`/`license_note`。
