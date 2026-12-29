# 2026-12-08 复核 GiveMotion（已在合集内）

用户提供 <https://github.com/givemotion/givemotion>。该项目已在 `code_motion` 分类、scope `core`，2026-11-12 收录；当时只有一条 README 证据和一句话描述。本次按最新 README 复核重写，不重复添加。项目总数仍为 141。

## 上游变化

固定提交由 `8a7949e6`（2026-11-12）变为 `6e0a75b4`，README 从简版扩成完整文档：12 种风格的 Agent 单次实测记录、与 Remotion/HyperFrames 的分轮对比、check/snapshot/review/analyze 工具说明、分段指纹重渲染、Node 20+/ffmpeg/Chrome 要求、7 款 OFL 字体与 THIRD_PARTY_NOTICES。

## 本次更新

- 描述改为 MIT 代码视频引擎：单文件 HTML/CSS/JS、check 查越界/重叠/对比度/节奏、snapshot 接触表、review/analyze 节拍与参考片核对、逐段渲染 MP4；零 npm 运行依赖，12 风格、竖屏、透明叠加与 data 多版本。
- 边界补齐：Node.js 20+ 与 ffmpeg、Chrome 本机探测或下载；不能生成真实/照片级素材；画质与耗时取决于 Agent 模型（作者 12 风格单次测试 9.8–45.4 分钟、147k–222k tokens），费用是 token 成本；Remotion/HyperFrames 对比为每题 1–2 次、单机、AI 评委的小样本；样片未独立复现；字体 OFL，第三方见 THIRD_PARTY_NOTICES。
- 证据从 1 条扩到 9 条：定位 L8、MIT/零依赖 L12、init/check/render L87、运行要求 L110、分段重渲染 L121、不能生成实拍 L128、check 项 L148、技法与字体 L153、实验自述小样本 L186。
- `reviewed_at` → 2026-12-08；分类、scope、baseline 不变。
- 四语 `locales/{en,es,hi,fr}/entries.json` 同步重写。

## 指标

137 stars、14 forks、30 天 31 次提交、90 天 266 次提交，最后提交 2026-12-06；维护分 73.1。GitHub 许可识别为 MIT。

## 未验证

未安装、未实机出片；能力与限制来自固定提交 README，作者样片和对比分数不代表本地可复现结果。

## 校验

`python scripts/refresh_metrics.py` → 141/141；`python scripts/build.py` → 16 个生成文件、141 个项目、5 语；`python -m unittest discover -s tests` → Ran 22 tests, OK;`python scripts/build.py --check` → 16 个文件一致。
