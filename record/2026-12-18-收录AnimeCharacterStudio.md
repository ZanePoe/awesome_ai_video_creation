# 2026-12-18 收录 Anime Character Studio

- 来源：<https://x.com/dycwjb5992363/status/2133472721027916073>
- 项目：<https://github.com/ycwdjb599-hub/anime-character-studio>
- 分类：`animation_infra` / `core`（与 `awesome_ai_design` 的 `studios` 条目互为同一项目的跨合集视图）
- 版本/提交：v0.1.2，`3aa91990d03097249467a0c4fd301e08d36badee`
- 指标快照：99 stars / 5 forks；仓库 2026-12-17 创建

## 核验结论

- 定位：Codex + Blender 的动漫风 3D 角色/头部建模 Skill。从用户有权使用的原画和/或 8–10 秒头部转面视频出发，流程支持 A 现成视频、B 用即梦等外部工具生成视频、C 仅用图片并标注推断。
- 能力：多视角拟合头型/五官/发/耳/后脑并设色；按需构建全身比例、服装、手指、骨架与权重；测试表情、眨眼/微笑、抬臂/行走等动作；用真实 Blender 渲染迭代，最差视角优先并保留已认可版本；区分视觉验收、技术检查与未完成项。
- 本地工具（可选）：Python 3.10+、FFmpeg/ffprobe，Blender 5.1.2 已测试；提供转面视频抽帧、参数化头部起稿、多角度/表情/360° 轨道渲染、HTML/MP4 轨道查看、参考叠线差异和 `.blend` 回读审计。Python CLI 仅标准库，Blender 脚本用自带 Python/NumPy；脚本不发送文件。
- 质量边界：质量百分比是人工看图目标（正脸 95%、30–45° 90%、60–90° 85% 等），关键视角底线 80%；明显失真/变脸/轮廓破坏/转动跳变算失败；脚本不自动计算 likeness 分数。A笺案例经过多轮建模、人工选稿与精修，工程/服装/原始视频不在包内；“未用 Tripo”为作者演示口径，未独立复现。
- 许可边界：v0.1.2 文件树无 LICENSE/NOTICE/COPYING，GitHub 许可字段为空；推文与 README 称免费并给 ZIP，但未给许可条款。公开可见不等于授权，默认保留全部权利，复用/修改/再分发/商用前需取得作者明确许可。
- 素材与外部服务：用户参考图/视频需自备授权；外部视频/图像工具（如即梦）的服务条款、费用、隐私与 AI 内容标识另计；Blender/FFmpeg/Python 依赖各自许可，生成角色与参考素材的肖像/著作权/商用条款另计。未安装、未实跑。

## 校验

- `python scripts/refresh_metrics.py`
- `python scripts/build.py`
- `python -m unittest discover -s tests -v`
- `python scripts/build.py --check`
