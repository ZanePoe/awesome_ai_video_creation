# 2026-12-24 收录 Drama Skills（short-drama-review）

- 帖子:<https://x.com/VC_kxs/status/2136029897055510673>
  - 帖子称 `short-drama-review` 是 Muse 技能，用 `Muse 说：装 short-drama-review 技能，审我这集短剧的剧本和分镜，先列最容易翻车的3处`
- 项目:<https://github.com/zenstory-ai/drama-skills>
- 分类:Agent Skills、MCP 与剪辑工具(`skills_mcp`)/core
- 证据提交:`cdb1f3aacd1427b46db347b3aa6a5d4a4646bb6e`（VERSION 0.14.2；仓库 2026-07-16 创建，截至刷新约 6,210 stars / 973 forks）
- 许可:MIT（Copyright 2026 drama-skills contributors）

## 核验
- 帖子所指项目是 `zenstory-ai/drama-skills` 的 `skills/short-drama-review/SKILL.md`。仓库 README 列适配 Claude Code、Codex、Antigravity 等支持 Agent Skill 规范的环境；**README 未提 Muse**，Muse 若是宿主/平台名称，安装方式仍为 `npx skills add zenstory-ai/drama-skills -y -g` 或直接让 Agent 导入仓库。
- 整套包为 12 个 Skill：short-drama（项目初始化/阶段调度/视觉定调/创作台）、novel-analyze、develop、write、assets、image-prompts、storyboard、video-prompts、produce、edit、breakdown、review；覆盖原著/对标拆解→分集剧本→视觉设定→图片提示词与分镜→视频提示词→确认后生产→剪辑成片→审查。
- `short-drama-review` 自身只有 SKILL.md + references + agents，无 scripts，零运行依赖；范围含原著/对标拆解、大纲、剧本、视觉设定、分镜、连戏锁、提示词、剪辑单、生成素材与整集成片。
- 输出问题单：`Blocker/Major/Minor/Note` + `REV-*` 编号，逐项写位置/证据/影响/修改要求/规则/负责 Skill；可落盘为 `审查/EP001-审查.md` 或口头回复，出处只引文件名、标题编号、行号或短摘录，不建隐藏 JSON/哈希。
- 规则：优先未参与执笔的独立审稿人，自检须标明；只出问题单/结论/返修分派，**不直接改原稿、不调用生成接口**；先查编号/链接/引用/时长/覆盖/凭据等硬账；上下游冲突要成对列原文；不空扣“AI 味/不够电影感”；只开最小局部补丁并保护被删强钩子；复审只核返修点不翻旧账。
- 软门禁：仅编号/路径/时长算术/安全等 100% 确定性机械/安全问题做脚本硬阻断；语义保真、连戏、台词溯源由上下文审定。Blocker 或未获创作者豁免的 Major 触发 REVISE；Minor/Note（craft_default/taste_option，如套路重复与节奏审美）不单独触发 REVISE，Major 可被创作者显式豁免；结论有 APPROVE/APPROVE_WITH_NOTES/PROVISIONAL/REVISE（成片 PASS/PROVISIONAL/REVISE/REJECT）。成片瑕疵六档：保留沿用/裁切避让/后期修补/建议重抽/必须重新生成/剪辑补回。
- 依赖边界：7 个带脚本的 Skill 需 Python 3.9+；`short-drama-edit`/`short-drama-breakdown` 另需 FFmpeg/ffprobe；可选 Remotion 文字/字幕叠层需 Node/npm/npx；5 个纯知识文档 Skill 零运行依赖（review 即其一）。本地自动化脚本面向标准中文目录、五份中文 Markdown 文档 + `剪辑单.md`；用于其他语言/已有项目时主要使用创作/审查指导层。
- 生产边界：`short-drama-produce` 通过项目外配置的平台密钥调用外部图像/视频/语音/配乐接口（README 列 Seedance、OpenAI GPT Image、MiniMax H3/Speech/Music 等），平台按量计费，先整批预览确认后再生成；无本地 GPU 要求。README 含 Hiapi 专属注册/充值赞助链接及 ZenStory 同组织项目链接。
- 账号/发布提示：平台密钥不外泄；用户原稿、素材、字体、生成内容与发布平台 AI 标识/版权规则需自行核验；审查不承诺播放量、过审、收益，也不能凭未提供的材料推断事实（需标未知，不能按文件名猜）。
- 未安装、未实跑。

## 校验
`python scripts/refresh_metrics.py`、`python scripts/build.py`、`python -m unittest discover -s tests -v`、`python scripts/build.py --check`；四语 `locales/{en,es,fr,hi}/entries.json` 同步补齐 description/boundary/license_label/license_note。
