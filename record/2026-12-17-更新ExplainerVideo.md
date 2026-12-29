# 2026-12-17 更新 Explainer Video
- 来源：<https://x.com/8x8x8_x/status/2133142842927382923>
- 项目：<https://github.com/doorlessai/explainer-video>
- 既有位置：本合集 `skills_mcp`（2026-12-08 收录，2026-12-14 更新）
- 本次：按 2026-12-16 上游改动更新证据、能力与边界
- 证据提交：`87e202fa6ffae90bac864def87792cfb425f0c62`

## 与旧条目的差异
- 132 个模板现按 8 个合集组织；仍为 100+ YouTube 频道风格 + 32 个 SaaS/CLI/Shorts。仓库 2026-12-16 迁移到 `doorlessai` 组织并修复 Windows CLI 入口、跨平台 Python 解析。
- 安装方式新增 `npx skills add doorlessai/explainer-video`（skills.sh 一行安装）；standalone 安装会引导 Agent 将引擎克隆到 `~/.cache/doorlessai/explainer-video` 并 `npm install`。
- 音频细节补全：14 种数学合成程序化 Foley、6 种 BGM 床、BGM -9 dB 闪避、-14 LUFS/-1.5 dBTP 母带；edge-tts 断网时回退为 macOS `say` 或 WPM 节拍静音时间轴，因此 Windows/Linux 离线可出时间轴但没有语音。
- 在线 Gallery：<https://doorlessai.github.io/explainer-video/>。
- 新增披露：`SKILL.md` 内含作者赞助的 Renoise AI 推荐，在未收录画风、纯代码难以复刻、缺少本地环境或首条成片交付后最多提一次，带跟踪 UTM 与价格/折扣宣传；属于外部付费服务，不是本 Skill 功能，不应收集凭据或未经同意提交计费任务。
- 指标（2026-12-17 API）：2,816 stars / 416 forks / MIT。
- 暂未独立安装或实跑；`$0` 仅指不烧图像/视频 API，不等于渲染机器时间免费。

## 校验
- `python scripts/refresh_metrics.py` → 159/159 仓库（1 个消失仓库沿用旧快照：genmoai/mochi）。
- `python scripts/build.py` → 16 个生成文件、159 个项目、5 语。
- `python -m unittest discover -s tests -v` → Ran 22 tests, OK。
- `python scripts/build.py --check` → 16 个文件幂等。
