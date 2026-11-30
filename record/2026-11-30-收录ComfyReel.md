# 2026-11-30 收录 ComfyReel

- 项目：<https://github.com/jtydhr88/ComfyReel>
- 分类：视频编辑器与制作工作台
- 定位：跑在自己 ComfyUI 里的开源无限画布影视工作台，剧本、角色、镜头、片段、音乐与配音都是节点，含 3D Director、多轨时间线 Smart Edit 与可驱动全部功能的 Agent/MCP
- 许可：MIT（`license_review.status = verified`，vendored 组件与模型权重许可另计）
- 来源：[用户提供的帖子](https://x.com/jtydhr88/status/2127029668553404576)（2026-11-29，@jtydhr88，作者自述发布帖）

指标：119 Stars、17 forks、90 天 73 次提交、最后提交 2026-11-30，创建于 2026-10-18，TypeScript，主页 <https://comfyreel.org>。功能与限制判断固定到提交 `4c854433cef3ec15f4b2f8ddc74a24756b6030a7` 的 `README.md`、`README.zh-CN.md` 与 `docs-site/guides/*`，未安装、未实机生成。

## 帖子说法与仓库核对

帖子的能力清单基本能在官方 README 对上行：画布节点与引用连线（L15）、Qwen Image 2.1 / Z-Image Turbo 出图与 MiniMax H3 带同步音频出片（L16）、图像工具的角度/重打光/扩图/九宫格角度与动捕（L17）、视频工具的 draft 转正、补拍、延长、两步视频编辑与主体移除（L18）、音乐/音效/配音/声音克隆与 26 内置音色（L19）、剧本与故事板（L20）、多轨时间线 Smart Edit 与 MP4/Premiere/CapCut 导出（L21）、3D Director 用blocking、灯光与手机当摄像机（L22）、角色工作室与内置 12 角色（L23）、ComfyReel Agent 与 MCP 由 Claude Code、Codex、Qwen Code、DeepSeek Harness、Hermes、CodeBuddy 或本地 LLM 驱动（L24）。README 比帖子多列了 CodeBuddy 一项。

帖子「Add more ComfyUI machines on your network」在 `docs-site/guides/comfyui-instances.mdx` 有对应说明：其他机器需以 `--listen` 启动接受网络连接，作业可手动或 Auto 分配，结果回传到本机，画布、历史与 Agent 看到同一份内容。

## 必须一起记下的限制与代价

- 它是 ComfyUI 的 custom_nodes 插件，不是独立软件：`git clone` 到 `ComfyUI/custom_nodes`、`pip install -r requirements.txt`、重启后打开 `http://127.0.0.1:8188/comfyreel/`（L31–L36）。
- 需自行安装所用模型权重：Qwen Image 2.1 覆盖出图与多数图像工具、MiniMax H3 覆盖视频，缺失项菜单会标出文件名；音频侧还依赖 Kokoro、CosyVoice 3、IndexTTS 2、VoxCPM2、Hybrid Demucs 等（L40、`docs-site/guides/models.mdx`）。字体库与部分模型在首次使用时自动下载，因此存在网络外发（L36）。
- 官方「Known limits」（L52–L55）：MiniMax H3 每段 5–15 秒，更长的要靠关键帧、超长视频或配乐驱动；视频编辑、主体替换与重制只吃 ≤15 秒片段，框选/涂抹式编辑要求固定机位；字幕擦除仅处理烧录的中英文字幕；语音停顿实际短于文本写法。
- Agent/MCP 会直接改动画布并调用生成，声音克隆与真人角色参考的授权需使用者自行确认；生成结果能否发布还取决于所用模型条款与素材授权。
- 许可：根 LICENSE 为 MIT；`nodes/vendor/mossformer2/` 移植自 ClearerVoice-Studio（Apache-2.0），`nodes/vendor/torchaudio_ports/` 的 Hybrid Demucs 分离与相位声码器来自 torchaudio（MIT 与 BSD-2-Clause），声明文件保留在各自目录（L63）。

分类理由：主入口是画布 + 时间线 + 项目文件的完整生产界面，按分类表归「视频编辑器与制作工作台」（与同为 ComfyUI 系的 OpenKatana 一致），不因其调用 ComfyUI 工作流而重复进「ComfyUI 与开源视频生成」。

## 校验

`python scripts/refresh_metrics.py` → 114/114；`python scripts/build.py` → 16 个生成文件、114 个项目、5 语；`python -m unittest discover -s tests` → Ran 22 tests, OK；`python scripts/build.py --check` 幂等。四语 `locales/{en,es,hi,fr}/entries.json` 补齐 `description`/`boundary`/`license_label`/`license_note`。
