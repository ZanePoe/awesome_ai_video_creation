# 2026-12-26 收录 Bloodshot

- 项目:<https://github.com/anomalyco/bloodshot>
- 帖子:<https://x.com/Gorden_Sun/status/2136779272560005409>
- 分类:代码成片与程序化影像（`code_motion`）
- 定位:Anomaly（OpenCode 母公司）开源的代码优先电影引擎——用 Blood 语言把整部影片写成 `t_ns -> Frame` 的确定性程序，单文件编译为约 5 MB 原生二进制、逐帧独立渲染，同一代码库覆盖 3D 建模贴图、路径追踪着色、模拟特效、2D 动效合成、剪辑与音频母带，并面向 Agent 快速迭代。
- 许可:MIT（根 LICENSE，Copyright (c) 2026 Anomaly）；捆绑字体 SIL OFL 1.1、NASA Moon Kit 数据需署名、LTC sheen 查表 Apache-2.0、Mie 散射函数 MIT，见 `THIRD-PARTY-NOTICES.md`；Blood 工具链、OpenImageDenoise、FFmpeg 编码器构建与示例素材另计。

## 核验结论

- **帖子模块清单基本属实**（README L17-L43）：3D 程序化建模（车床/扫掠/放样/样条、稀疏 SDF 布尔与雕刻至 1024³、16 位程序化 PBR、HDR 环境、glTF/GLB 导入导出）；路径追踪与着色（Apple Silicon 硬件加速 MetalRT、Linux 无头 CPU/WGSL、OpenPBR、色散/次表面散射/湿润/毛发纤维、物理相机 AgX/OCIO 调色、可选 OpenImageDenoise）；模拟与特效（流体/浅水/火焰烟羽、碎裂、毛发梳理、程序化树木、粒子、电弧、角色绑定与口型 viseme）；2D 动效与合成（动态字、图层/遮罩/哑光、平面与点跟踪、GPU shader、linear EXR）；剪辑与交付（多轨时间线与 `project` CLI、剪切/变速/LUT、H.264/HEVC/ProRes/EXR 导出）；声音与母带（画面声音同节拍网格、合成拟音与音乐、采样触发、对白闪避、BS.1770-4 响度）；Agent 迭代（渲染前 CPU 毫秒级逐帧检查、`--pick`、`catalog`、`measure`/`qa`、`--set` 免重编译调参）。
- **Agent Skill**：`skills/bloodshot/SKILL.md` 定义影片即 `t_ns -> Frame`，流程为 catalog 发现 API → 写片并 `verify` 至 CLEAN → `--set`/`--stills`/`--pick` 审看 → `render` 后 `qa` 验收，并有 15 份 references 与示例片（Celadon 2.0 秒 3D 路径追踪、Copper Relay 2.5 秒 2D+音频，`docs/films.md` L10-L11）。
- **与帖子的差异/边界**：
  - 仍属极早期：README L14 明示 0.1.0 在 1.0 前无向后兼容、目标 Blood 0.0.23；setup 按 `scripts/BLOOD_SHA` 在本地安装固定工具链（`docs/setup.md` L31）。
  - 平台分叉：正式发行只有 macOS arm64（签名公证）与 Linux x86_64（ed25519 签名）独立 CLI，另经 Homebrew/AUR；源码构建需 macOS 15+ Apple Silicon + Xcode 命令行工具或 Linux 系统包（README L85-L89）。
  - Windows x64 为实验性源码构建：无已发布下载、无 `bloodshot update`、`bloodshot frames` 不可用（改用 `review`），见 `docs/setup.md` L105、L182-L184、L202。
  - 路径追踪在 Linux 无头走 CPU/WGSL、GPU 计时目标只对 macOS；最终帧需跨 CPU 主存，部分效果与调色仍为 CPU 路径（`docs/setup.md` L83-L101）。
  - 约 5 MB 二进制、逐帧确定性、CPU 毫秒级检查与示例渲染均为作者口径，未安装、未实跑、未独立复现。
  - 许可分层：根 MIT 之外，捆绑四款字体为 SIL OFL 1.1（Anton、IBM Plex Mono 含 Reserved Font Name、OpenMono，`THIRD-PARTY-NOTICES.md` L7-L18）；月球数据派生自 NASA CGI Moon Kit 需署名（L22-L24）；LTC sheen 查表为 Apache-2.0（L28-L29）；HEVC 的 libx265 路线为 GPL FFmpeg 构建（`docs/setup.md` L170）。
  - `bloodshot update` 只更新直装渠道并拒绝 Homebrew/AUR/Nix 安装（README L62-L63）。
- 证据固定提交:`78ff0eb702c5da1518965bfacb27af1e851424fe`（默认分支 `dev`，2026-12-25 创建、2026-12-26 仍在推送，刷新快照约 1,541 stars / 50 forks）。

## 校验

`python scripts/refresh_metrics.py`、`python scripts/build.py`、`python -m unittest discover -s tests -v`、`python scripts/build.py --check`；`locales/{en,es,fr,hi}/entries.json` 同步补齐 `description`/`boundary`/`license_label`/`license_note`，非中文条目 CJK 检查为 0。
