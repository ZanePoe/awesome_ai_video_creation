# 2026-12-25 收录 Mannequin Master（白模制作）

- 帖子:<https://x.com/Rakel076/status/2136007135670530455>
- 项目:<https://github.com/DASungta/mannequin-master>
- 分类:Agent Skills、MCP 与剪辑工具（`skills_mcp`）/`core`
- 证据提交:`e68e1d8a9fe0eb7dfa224cf3c163cf50a4d8838d`（仓库 2026-12-10 创建，约 370 stars / 54 forks）
- 许可:根仓库 MIT；`mocap/` 动捕链路受 GVHMR/SPL-X 非商用条款约束

## 核验
- 帖子核心属实：Agent Skill + 本地脚本把电影/视频片段转成红白石膏素体 + 绿幕的“白模动作母版”，保留动作、走位、节奏、视线、剪辑点，去演员长相/服装/布景；可作为 Claude Code 等支持 `SKILL.md` 的 Agent Skill，也可单独跑脚本。
- 交付流程（SKILL.md 六步）：取源（切点表、逐帧动作表、叠化改硬切）→ 近景只糊头去肖像 → 写白模提示词（单镜头/多镜头/群戏/道具/镜头运动）→ 视频参考生成 → 逐帧对照验收、红色校正、红白整镜对调修复 → 拼接/剪镜/合回原配音/原片对照。
- 平台不绑定：只要求“视频参考生成”能力；已验证 YouArt MAGI-2 Reference（单镜头、多镜头快切、约 15 秒多人群舞、二十多人群戏，横幅/竖幅）；MiniMax H3 仅在 YouArt 上验证单镜头，官方 API 文档为整理未直接调用；适配器文档含 `youart.md`、`minimax-h3.md` 与适配模板。
- 本地脚本：`new_shot.sh`、`scene_cuts.sh`、`hard_cut.py`、`precolor.py`（GPU 糊头，默认只糊头不涂色）、`blur_face_span.sh`、`qa_sheets.sh`、`compare_sheet.sh`、`fix_red.sh`（只动红色）、`swap_matrix.py`（需 RVM 权重）、`swap_colors.py`（无 RVM 退路）、`concat_shots.sh`、`mux_audio.sh`、`compare_stack.sh`。
- 依赖：ffmpeg/ffprobe（建议 6.0+）、bash 3.2+、Python 3.9+ 跑大部分脚本；GPU 脚本需 PyTorch、ultralytics、opencv-python-headless、numpy；`swap_matrix.py` 另需自行下载 `rvm_resnet50_fp32.torchscript`；CPU 可跑但慢一个数量级。
- 帖子披露的坑均与文档一致：糊过头后表情/口型不跟原片，只能靠提示词；红色素体几乎每次偏砖红/偏橙，需 `fix_red.sh` 校色；头发/裙摆甩动被去掉；后排小人手型/道具偶有出入；另有过曝/绿幕小点/开头残影/镜头切点误报等排查项。
- `mocap/` 下游：GVHMR 解红/白两人身体动作、2D 贴回画面、手型/手腕关键帧、Blender 5.2（验证版）导出 `.blend/FBX/BVH`，再拆机位、套 Mixamo 角色渲染；需 NVIDIA 显卡（RTX 2070 8GB 验证）、GVHMR 环境与权重、SMPL-X（注册后下载，导出 FBX 含 SMPL-X 网格不得再分发）；画外/遮挡肢体靠猜、深度误差、手接触/滑步 10–20 cm、无表情且手指只有预设；整套仅非商业使用。
- 边界与许可：
  - 电影/视频片源仅个人非商用；上传前须用户同意并在本地只糊头去肖像；有一帧露脸就不上传；平台版权拦截后换模型或自拍动作，不用翻转/调色/裁切伪装绕过；糊过头仍被拦即停止试探；提示词不写原作角色名/演员名；仓库不含电影画面或生成视频。
  - 根 LICENSE 为 MIT（Copyright 2026 DASungta）；提示词骨架改编自 gnipbao/video-to-mannequin（MIT，已在 `THIRD_PARTY_NOTICES.md` 署名）；`mocap/scripts/mm_gvhmr.py` 沿用 GVHMR 非商用条款、不适用 MIT；其余 mocap 脚本虽为 MIT 但依赖 GVHMR 与 SMPL-X 研究许可，实际只能非商业；运行时自行安装/下载的 ultralytics/YOLO 为 AGPL-3.0、RVM 权重为 GPL-3.0；Blender 为 GPL；商用 SMPL-X 授权经 Meshcapade。
  - 作者给出的实测镜头类型与数量（如 14 秒约 25 人群戏）为自测口径；未独立复现、未安装实跑。

## 校验
`python scripts/refresh_metrics.py`、`python scripts/build.py`、`python -m unittest discover -s tests -v`、`python scripts/build.py --check`；四语 `locales/{en,es,fr,hi}/entries.json` 同步补齐 description/boundary/license_label/license_note。
