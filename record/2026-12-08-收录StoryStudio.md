# 2026-12-08 收录 Story Studio

来源：用户提供的仓库 <https://github.com/konlu/story-studio>。本合集 136 → 137 个项目。

- 项目：<https://github.com/konlu/story-studio>
- 分类：Agent Skills、MCP 与剪辑工具
- 定位：历史与真实人物故事类中文短视频的一站式 Agent Skill，从选题/口播稿到可编辑剪映专业版草稿
- 许可：CC BY-NC-SA 4.0（禁止商用）

## 构成

`SKILL.md` 用写作（`write`）、配图（`illustrate`）、剪映草稿（`draft`）三个开关控制交付范围，可整条流水线也可只做一段：

- 写作：历史叙事与「玉玲」人物故事两套 Writing-DNA，内置 57 篇历史 + 300+ 篇人物高赞逐字稿与钩子拆解；强调先建事实表/时间线，区分正史、争议与演义。
- 配音：豆包语音 V3 双向流式 TTS（`seed-tts-2.0` / `seed-icl-2.0`），或用户自备 MP3；密钥存 DPAPI（Windows）或 0600 文件，合成后校验音频并记录哈希，避免同稿重复扣费。
- 字幕对齐：Coli（基于 sherpa-onnx）本地离线识别生成逐字 SRT，并核对定稿人名/地名/专名。
- 配图：历史写实、厚涂历史漫画、黑白纪实三套画风，内置 12 张正文参考图与封面；Audio-First，按约 8 秒/镜切分，逐镜做时代与年龄阶段考据。
- 剪映草稿：`pyJianYingDraft==0.3.1` 直接生成剪映专业版工程，9:16 1080×1920、30fps，自动写慢推拉与切点 Punch Zoom 关键帧；导出前跑 `check_handoff.py` 语义/时间轴核验；可选 FFmpeg 本地渲染 `final.mp4`。

安装支持 Agent 对话安装、手动 clone 到 skills 目录，或 zip 内 `install.bat` / `install.sh` / `install.ps1`。首次调用由 `bootstrap.ps1` / `bootstrap.sh` 在用户数据目录按需安装 Python 3.11（uv）、Node 20+、Coli、FFmpeg、pyJianYingDraft 等；只写稿不会装多媒体组件。

## 边界

- **许可**：CC BY-NC-SA 4.0，仅个人学习交流与非商业创作；README 明确禁止商业转售、付费二次打包、商业课程分发或作为付费工具提供服务。按合集口径记为 `source_available`（非 OSI 开源且有非商业限制）。
- 内置语料只用于叙事结构、钩子与写作技法研究，不是已核实史实；参考图/封面为 AI 或作者样例，不是历史原照。
- 豆包 TTS 与宿主生图工具按服务商计费，Skill 本身免费；Agent 在首次合成或批量生图前会征求确认。
- 剪映草稿目录与桌面版依赖平台：Windows 可检测并协助安装，macOS/Linux 的导入与草稿兼容性需自行验证；成片质量与史实准确性仍需人工复核。
- 依赖 pyJianYingDraft（Apache-2.0）、Coli、sherpa-onnx、FFmpeg、豆包 TTS 等，各自许可/条款。

功能判断固定到默认分支提交 `6a95820d297c2663a9a7f4a197c11b68c34d0457`（2026-11-24）的 README、`SKILL.md`、`LICENSE` 与目录树；未运行 bootstrap、未合成配音、未生成剪映草稿。

## 校验

`python scripts/refresh_metrics.py` → 137/137；`python scripts/build.py` → 16 个生成文件、137 个项目、5 语；`python -m unittest discover -s tests` → Ran 22 tests, OK；`python scripts/build.py --check` → 16 个文件一致。四语 `locales/{en,es,hi,fr}/entries.json` 同步补齐 1 条；指标快照 `2026-12-07T16:44:06+00:00`（1,364 stars、291 forks、90 天 5 次提交）。GitHub 许可识别为 `NOASSERTION`，人工核验为 CC BY-NC-SA 4.0。
