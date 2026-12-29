# 2026-12-28 更新 cinetic 至 Cinetic Studio 3.1

- 项目：<https://github.com/Leonxlnx/cinetic>
- 来源帖：<https://x.com/ilovek8s/status/2135672662374445339>（“代理驱动动效工具 Cinetic v3”）
- 分类：代码动效与程序化视频（`code_motion`），`scope: core`
- 固定证据提交：`07e41b240ad41e3831732b2257e491882b6c4ef3`（此前条目固定于 `95252313`，2026-12-03）
- 许可：MIT（Copyright (c) 2026 Leonxlnx）

## 核验结论

该仓库此前已收录（2026-12-03 动效分诊，v2 Remotion 套件口径）。来源帖指向 v3，上游主分支较旧证据提交 ahead 30，已发布 Cinetic Studio 3.1（CHANGELOG 2026-12-26），本次按帖更新既有条目而非重复新增。帖子核心属实：Studio 是专为 coding agent 的动效 Skill，给一段发布/演示/更新/解说简报即协助写脚本、动画画面、卡音乐、检查导出，交付成片与可改源码；支持拷入 skills 目录、`npx skills add Leonxlnx/cinetic --skill cinetic-studio`、Codex CLI 与 Claude Code 插件安装；默认横版 1920×1080 60fps，本地工具用 Python 3.10+ 与 FFmpeg，插件同时含 Cinetic 2 Remotion 套件供旧项目继续使用（新片用 Studio，旧项目继续用 `cinetic`）。3.1 新增词内视频、文字沿路径弯曲、按录音对齐逐词时机的 phrasing 编辑器及图形叙事指南；SKILL 要求文件夹外交付可播成片与可编辑源码、静音也须讲清要点、先交成片再交源码/重建路径并标注虚构/实拍/重建与署名、仅发布获授权内容。核验时约 14,181 stars / 891 forks，未安装、未实跑。

## 边界

- 不是一键出片：最终质感取决于简报、分镜描述与审美微调，帖子“别指望一句 Prompt 直接出大片”与 README 一致；仓库示例、launch film 与 field tests 为作者自测，未独立复现。
- v3 依赖：本地工具需 Python 3.10+ 与 FFmpeg（libx264/ffprobe）；绘图、音频、审片工具另需 `numpy scipy skia-python uharfbuzz opencv-python-headless`；Canvas 逐帧导出可选 Playwright 与本地 Chromium；宿主为 Codex/Claude Code 插件或 skills 目录。
- 选用 v2 Remotion 套件另需 Node 22+、ffmpeg 6+（含 ffprobe）与首渲 Remotion headless Chromium；Remotion 对 ≤3 人公司免费、较大营利团队需公司授权。
- 音效/音乐：Studio 音效目录为外链录音，按各自条款并须随片署名（记录艺术家、许可、URL、署名与编辑）；发布片及第三方资产与 skill 包分离；旧口径的 Simple Icons/Mixkit 已被新 README 取代，不再沿用。
- 与同作者 taste-skill 属不同产品线，不要混用安装名。

## 校验

`python scripts/refresh_metrics.py`、`python scripts/build.py`、`python -m unittest discover -s tests -v`、`python scripts/build.py --check`（结果见提交说明）；四语 `locales/{en,es,fr,hi}/entries.json` 同步改写 `description`/`boundary`/`license_note`。
