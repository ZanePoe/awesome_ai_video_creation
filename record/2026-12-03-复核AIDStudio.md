# 2026-12-03 复核并更新 AID Studio 条目

用户要求把 <https://github.com/shijue-aid/aid-studio> 加入本合集。核对后确认它**早已收录**：`data/projects.json` 中 `shijue-aid/aid-studio`，分类「视频编辑器与制作工作台」(`workbenches`)、`scope: core`，首版核验日期 2026-11-23，证据固定在 `9b78452d047b577d31d301c8998287139c93a312`。因此本次不新增条目，而是复核并补全。

## README 未变，指标已变

把固定提交的 README 与当前默认分支头 `af612b82666a3ca4c1cac0257e1bde6a44991217` 的 README 逐字比对：**192 行完全一致**，功能描述没有过时。变化的是仓库指标：Stars 1,875 → 1,907，forks 417，30 天 46 次提交、90 天 116 次，最后提交 2026-12-03T01:31:27Z。

## 更新内容

| 字段 | 旧 | 新 |
| --- | --- | --- |
| `evidence_commit` | `9b78452d…` | `af612b82666a3ca4c1cac0257e1bde6a44991217` |
| `evidence` | README L13、L43、L46 三条 | README L13、L47、L131、L170、L192 五条 |
| `reviewed_at` | 2026-11-23 | 2026-12-03 |
| `description` | 罗列剧本/角色场景/分镜/生成/配音/画布/3D 预演 | 补上管理后台（模型、计费、Agent/Skill、计算节点） |
| `boundary` | 「部署需要 MySQL、Redis、Docker 等依赖」 | 写清系统与最低资源、安装器来源、资产包导入方式、案例广场审核与双托管 |
| `license_review.note` | MIT + NOTICE 第三方归属 | 追加版权主体「光子讯息（杭州）科技有限公司」 |

分类、`scope`、`baseline` 不变；四语 `locales/{en,es,hi,fr}/entries.json` 同步重写，`zh` 回落 `data/projects.json`。

## 复核到的事实（取自固定提交的 README）

- 五个入口：流程化创作、无限画布、导演台、3D 预演台、**管理后台**（配置模型、计费与业务绑定，管理 Agent、Skill、计算节点和任务）（L41–L47）。
- 生产部署要 **64 位 Linux**；中间件同机部署且未启用 RocketMQ 时，最低 **2 核 CPU / 4 GB 内存 / 40 GB 磁盘**（L131）。统一安装器命令从 **AtomGit API** 下载后运行，首次部署先生成配置再初始化（L133–L136）。
- 本地开发需 JDK 17、Maven、Bash、OpenSSL、Docker，并用仓库脚本起 MySQL 与 Redis（L143–L151）。
- 官方示例图片、音频、视频资产包**随版本单独分发**，沿用原对象键，可导入本地存储、OSS 或 COS（L170）。
- 案例广场的成片与画布**需审核通过才公开展示**（L62）；仓库同时托管在 GitHub 与 AtomGit（L6–L8、L159）。
- 许可 MIT，**版权归光子讯息（杭州）科技有限公司**，第三方声明见 NOTICE（含 RuoYi-Vue）（L192）；模型调用、存储与计算可能产生费用（L49）。

未安装、未实机部署，功能与门槛均以上述 README 行为准。

## 校验

`python scripts/refresh_metrics.py` → 114/114；`python scripts/build.py` → 16 个生成文件、114 个项目、5 语；`python -m unittest discover -s tests` → Ran 22 tests, OK；`python scripts/build.py --check` 幂等。
