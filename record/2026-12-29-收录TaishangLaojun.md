# 2026-12-29 收录太上老君（AI 短视频编导）

- 项目：<https://github.com/liuhaisi2026212-maker/taishang-laojun>
- 分类：Agent Skills、MCP 与剪辑工具（`skills_mcp`）
- 定位：面向抖音/小红书/视频号口播创作者的中文 Agent Skills 包；总控 Skill《太上老君·AI 炼丹炉》按任务调度访谈、找对标拆爆款、选题、系列策划、开头结构、完整成稿、发前合规排雷、标题、复盘与变现承接等八个子 Skill，附精简/完整两份自包含 Bot 系统提示、去 AI 味规则与两个纯 Python 检查器（AI 味 linter 扫假对比句式、compliance linter 扫合规雷区），并提供三轮改稿与陪练工作流。
- 许可：CC BY-NC 4.0（署名、非商用）；GitHub SPDX 为 NOASSERTION。第三方声明见 `THIRD-PARTY-NOTICES.md`（Humanizer/Humanizer-zh 等为 MIT）；结构设计参考 `dontbesilent/dbskill`，该仓库许可另行核验。

## 核验要点

- README 说明安装方式：电脑端用 Codex/Claude Code 执行 `npx skills add liuhaisi2026212-maker/taishang-laojun -g --all` 全量装八个技能（需 Node.js）；手机可用精简版 Bot 文本粘贴或附件发送；也可整仓作为项目安装。不假定所有宿主兼容，结构校验通过不等于真实宿主使用验收。
- `docs/install-guide.md` 明确这是文本技能包，不内置视频下载器、剪辑器或模型服务；八个技能必须作为同级目录连同 references 一起安装，缺一会影响引用；Bot 文本可能被宿主设定框截断，普通附件不等于系统级安装。
- 方法来源为作者（柳爷）本人作品与口述经验，README 与 `docs/validation.md` 明确：未验证真实课堂成绩、播放、涨粉、收入或成交，未做真实账号发布与转化验证，WorkBuddy 等平台未实测；作者口述效果不等于逐条因果验证。
- 完整私人语料不随仓库发布；使用者的个人素材、底味与客户资料不进公共仓库；仓库文档（配方全集、Bot 提示、案例口播节选）为 CC BY-NC 4.0，商用需另行授权。
- 验证记录包含模拟用户对话、分发包完整性检查（`scripts/check_package.py`）、AI 味 linter 与文件校验，但文件检查不保证每次回答准确；未安装、未实机生成稿件。

## 校验

`python scripts/refresh_metrics.py` -> 180/180 仓库（快照截至当前 main）；`python scripts/build.py` -> 16 个生成文件、180 个项目、5 语；`python -m unittest discover -s tests` -> Ran 22 tests, OK；`python scripts/build.py --check` 幂等。四语 `locales/{en,es,fr,hi}/entries.json` 同步补齐 `description`/`boundary`/`license_label`/`license_note`。
