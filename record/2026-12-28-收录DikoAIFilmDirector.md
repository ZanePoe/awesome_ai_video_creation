# 2026-12-28 收录 Diko AI 影视总导演

- 项目：<https://github.com/zhaidike123456ai-ux/diko-ai-film-director>
- 来源帖：<https://x.com/servasyy/status/2136410558421422300>（转引 <https://x.com/DeRonin_/status/2136177848843182384>“$150 做 4 分半 AI 打戏”教程）
- 分类：Agent Skills、MCP 与剪辑工具（`skills_mcp`），`scope: core`
- 固定证据提交：`ef2a5181480c2a7b28713edeaae2fb69ee6aaaad`
- 许可：无 LICENSE 文件（`unverified`）

## 核验结论

帖子提到的 Diko 仓库就是 `zhaidike123456ai-ux/diko-ai-film-director`（中文名“Diko AI 影视总导演”，核验时 102 stars / 9 forks，最后推送 2026-12-21）。README 与帖子一致：整套 6 个 Skill（总导演 `diko-ai-film-director`、编剧 `diko-screenwriter`、导演 `diko-director`、美术资产 `diko-image`、可灵 `diko-kling`、即梦 `diko-seedance`）全部放在隐藏目录 `.agents/skills/` 下，均有 `SKILL.md`、`agents/openai.yaml` 与 `references/`；根目录 `SKILL.md` 只是整仓调用入口，不是第 7 个模块。

- 安装：`scripts/install.py` 只读写本地文件、无网络访问、仅用 Python 3.8+ 标准库；`--dest` 安装、`--check` 只读校验并打印「校验通过 6/6」、`--update` 先备份有差异的旧模块到 `diko-backup-…` 再替换并可回滚。README 明确说只识别根目录 `SKILL.md` 的安装器可能漏装，也可手动完整复制 6 个文件夹。
- 即梦细节属实：`diko-seedance` 覆盖即梦/Seedance 提示词、参考绑定、Diko V8 五段格式（STYLE LOCK / 参考图锚定 / CLIP / BGM & 声音设计 / NEGATIVE）与 A/B 生产卡；但“五段”与生产卡在 `references/production-handoff.md`，README 表格第 28 行只以一句话概括。
- 默认手动生成：README、AGENTS.md 与总导演 SKILL 均规定默认只交可复制创作稿，不查官网/版本/参数、不试跑 CLI/MCP、不检查登录额度、不打开网页或应用；只有明确委托“代为操作”且已接入对应 CLI/MCP 时才执行，且禁止通过浏览器/桌面控制操作平台。专名改写默认关闭。
- 可灵与即梦分工：`diko-kling` 针对 Kling 4.5 Preview（本地记录 2026-12-14：单次 45 秒、提示词 16,000 tokens 为参考），默认在每条可复制提示词写入「全程禁止生成背景音乐（BGM）或配乐」，仅用户明确要求时才解除；`diko-seedance` 为新视频稿未指定目标且无约定时的默认目标；可灵 4.5 Preview 图生每条只用一张首帧；未指定格式且强表现二维动作的完整多镜稿默认展开十一部分。导演 Skill 要求新排或实质改镜必须由主创调用子智能体独立审镜（首镜通过再续写），新写完整视频执行稿/实质返修按对应 Kling/Seedance 规则调用子智能体审稿。
- 附带脚本：`scripts/init_project.py` 建项目目录不覆盖已有记录；`diko-seedance/scripts/check_asset_names.py` 从 stdin 读一条提示词逐字核对 `《@…》` 资产名。未安装、未实跑、未用宿主生成。
- 来源帖中 DeRonin 教程的具体数字（122 条素材、25 小时剪辑、前 30 秒 56 分钟、$150 生成费、4K 30fps AIGC 超分 210.98 积分、45 秒约 20 个镜头、480p 草稿再 1080p、动漫别插 60fps 等）均为个人创作者口径，不在本仓库内，未独立验证，已作为边界记录。

## 边界与许可

- 是 Agent Skills 包，不是生成平台/模型/渲染器；依赖能读取 `SKILL.md` 的宿主 Agent；Diko 的独立审镜/验稿依赖宿主主智能体可调用子智能体（没有子代理时按文档自行复核），视频提示词是否可用仍取决于目标模型、素材与后续生成，未独立验证成片效果。
- 引用资料为本地记录，不实时核实平台现行参数；可灵、即梦/Seedance 平台条款与角色/同人 IP 版权风险由使用者承担，商业使用需自行确认；来源帖明确提醒同人 IP 不建议变现。
- 许可：固定提交文件树仅有 `THIRD_PARTY_NOTICES.md`，无 `LICENSE`/`COPYING`；GitHub `licenseInfo` 为空，README 也无许可章节；`THIRD_PARTY_NOTICES.md` 说明二维作画示例收录自可灵 4.5 提示词资料的 Pages 版。未明示授权即默认保留权利，不是开源许可；自行学习/引用与打包商用前需向作者确认授权。

## 校验

`python scripts/refresh_metrics.py`、`python scripts/build.py`、`python -m unittest discover -s tests -v`、`python scripts/build.py --check`（结果见提交说明）；四语 `locales/{en,es,fr,hi}/entries.json` 同步补齐 `name`/`description`/`boundary`/`license_label`/`license_note`；`data/projects.json` 收录 59 条证据。
