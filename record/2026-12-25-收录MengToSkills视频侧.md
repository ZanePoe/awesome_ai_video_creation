# 2026-12-25 收录 Meng To Skills（视频/3D 侧）

- 帖子:<https://x.com/Kira199601/status/2136215841532166205>
- 项目:<https://github.com/MengTo/Skills>
- 分类:Agent Skills、MCP 与剪辑工具（`skills_mcp`）/`core`
- 证据提交:`e822e1e038c94172ed35ecf986c81249795bb7a8`（仓库 2026-02-03 创建，约 13,924 stars / 1,447 forks）
- 许可:MIT（Copyright (c) 2026 Meng To）

## 核验
- 同一仓库固定提交 git tree 实有 310 个 `SKILL.md`、12 类；与视频/动态影像和 3D 相关的类别为：14 `video-editing`、9 `procedural-film`、7 `media`、51 `3d`、7 `game-combat`，以及游戏开发中的 VFX、角色与镜头流程。
- 代表技能：`video-editing/techniques-short`（55 秒 9:16 “如何制作”竖屏短片，1080×1920 60fps，真实页面录制/提示词/字幕/克隆声）、`review-video-scenes`（时间码 QA，保留已批准人脸口型，不本地补嘴）、`long-video-to-short`、`plan-youtube-tutorial`、`html-explainer-video`（HTML 场景逐帧渲染 + Fil 视频编辑器 MCP + Playwright + ffmpeg）、`html-reel`、`url-to-motion-design`、`digital-twin`/`create-ai-avatar`、`procedural-film/*`（Three.js 第一人称短片导演、运镜、转场、手部、眼镜、3D 写实布光）、`3d/*`（Three.js 场景/Blender 重打光/角色布料）、`game-combat/*`（元素法术、闪电/冰火/水晶 VFX）。
- 证据与截图：README 的 Exuvia/Saltmere/Cloud Pass/What the Hand Remembers 等案例；`DEMOS.md` 列出 demo 与复刻 prompt；`SCREENSHOTS.md` 记 160 个已捕获 demo。插画 8/10 盲评、digital-twin 的 160+ 编号 still、20+ talking drafts、语音 8.7→9.2/10 均属作者自测，未独立复现。
- 依赖：Playwright/Chromium、ffmpeg、ImageMagick、Python/Node、uv、whisper.cpp、macOS Vision、Blender、Fil MCP；外部按量计费服务包括 Seedream/GPT Image、HeyGen Avatar 6（约 $0.10/秒 1080p）、ElevenLabs、Tripo3D 等。部分技能引用作者本机路径/账户与 Fil 工作流，不能直接照搬。
- 发布与安全边界：`techniques-short`/`digital-twin`/`tiktok-post`/`short-release` 文档写明花费前报价、记录 ledger、公开发布须 owner 当轮 typed yes、仅本人或书面同意的人脸/克隆声、平台登录由 owner 操作、AI 内容按平台要求标注；但这些都是提示词层约束而非硬沙箱。`tiktok-post` 还说明 TikTok Studio 内置 pane 无法附加文件、不得代输密码/验证码。`review-video-scenes` 要求先给时间码修复提案并经批准，不可用本地/开源嘴型修补已批准表演。
- 许可：根 `LICENSE` 为 MIT（Copyright (c) 2026 Meng To）；部分技能目录另有 MIT LICENSE。demo 内 Three.js、Geist 字体（SIL OFL 1.1）、Leon Lin 声音（MIT）及其他第三方/子目录资产各自保留许可；外部服务、肖像/克隆声音、品牌、平台 AI 标识与生成内容权利另计。未安装、未实跑。
- 同一仓库的设计侧也按内容索引到 AI 设计合集（另见该合集同日记录），分类与边界按各合集视角分别记录。

## 校验
`python scripts/refresh_metrics.py`、`python scripts/build.py`、`python -m unittest discover -s tests -v`、`python scripts/build.py --check`；四语 `locales/{en,es,fr,hi}/entries.json` 同步补齐 description/boundary/license_label/license_note。
