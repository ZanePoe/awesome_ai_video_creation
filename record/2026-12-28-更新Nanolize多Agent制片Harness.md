# 2026-12-28 更新 Nanolize：多 Agent 制片 harness 与成片用量表

来源帖：<https://x.com/qinghaiwu9527/status/2136664841226252763>
条目：`NVlabs/nanolize`（既有，未重复新增）
证据提交：`86f986f61e952ad874374a022cc443702a423755` → `6f3f671613979d70f3595dba2af8777c04e63d56`（主分支 ahead 33；仓库创建于 2026-12-04，Apache-2.0，当前约 4,096 stars / 321 forks）

## 新核验到的能力

- 仓库现分三层：`nano-code2video/skill/`（原 `nano-skill/nano-code2video/` 路径已迁移）单 agent 代码成片 Skill；`nano-code2video/harness/` 多 agent 协作制片系统；`nanolize/` 仓库重写 CLI。`docs/product-mode.md` 的 `product=video` 重写模式仍在。
- harness 自标 Research preview：`README` 描述 brief → 分镜契约（shot contract）→ 多 agent 并行建模与灯光/相机提案 → lock 校验和与 evidence checks 绑定预览版本 → 匿名评审与修复轮次 → GPU 渲染农场分帧 → 合轨与编码校验；支持 pool 快照与任务日志恢复。
- README 新增 7 部成片的生产用量表（含配套会话，可跨多轮运行与人工修改；模型成本按历史费率估算、不含 GPU 费用）：
  - Apollo 11（232 秒）：14,271 个 agent 会话、23,381M tokens、$14,660.39、500.43 GPU 小时
  - Rally in the Rain（40 秒）：515 个 agent 会话、6,281M tokens、$4,518.60、731.30 GPU 小时
  - Space Elevator（28 秒）：1,103 会话、1,833M tokens、$1,211.43、39.44 GPU 小时
  - Nano Interstellar（30 秒）：761 会话、1,039M tokens、$703.72、25.40 GPU 小时
  - The Last Bowl（30 秒）：364 会话、1,088M tokens、$691.30、41.18 GPU 小时
  - Relay Station（15 秒）：172 会话、598M tokens、$376.60、22.81 GPU 小时
  - The Watchmaker（15 秒）：181 会话、548M tokens、$358.44、25.08 GPU 小时
- harness 运行门槛：Linux Slurm 集群、已登录 Codex CLI 与 Claude Code、Blender 4.5 LTS / FFmpeg / bubblewrap；最小示例需 1 个 4 卡 CUDA 节点与付费模型会话（960×540 输出）；CPU smoke test 用 stand-in agent、无需模型登录但占用集群 CPU，仍需 `tools.codex_package` 指定的 Codex CLI 目录；生产示例默认设置 80 GPU 上限，需人工审核。
- 许可：harness 为独立子树，自带 `LICENSE`（Apache-2.0）与 `NOTICE`，第三方资产与 Blender 等见其 `THIRD_PARTY_LICENSES`。

## 帖子口径核对

- “515 个智能体连跑 33 小时、烧 62.8 亿 token、4518.60 美元、搭出一辆拉力赛车”：README 表对应 Rally in the Rain 的 515 个有记录用量的 agent 会话、6,281M tokens、$4,518.60 模型成本、731.30 GPU 小时；“33 小时”未在 README 出现；用量表口径明确“Agents 计为有记录用量的会话”，不等于 515 个并行实体。
- “nano-skill 把 token 费用压低 69.3%”：README 为 23 组 Code2Video 对照平均 token 少 68.7%、代码小 51.4%、成本低 53.2%；69.3% 未在 README 出现（帖子前文写“三分之二”）。
- 此前边界中“未见多 Agent 电影系统实现”已不成立，本次改写为 harness 形态与集群门槛；7 部成片的用量均为作者统计，未独立复现。

## 条目变更

- `description`：补 harness 流程与 7 部成片用量示例。
- `boundary`：补 harness 的 Research preview、Slurm/4 卡 CUDA/登录与付费会话、CPU 冒烟、80 GPU 生产上限、用量表口径与帖子 33 小时/69.3% 偏差。
- 证据：从 23 条增至 37 条，路径随 `nano-code2video/skill/` 迁移与 `harness/` 新增；全部固定到新提交。
- 四语 `locales/{en,es,fr,hi}/entries.json` 同步更新，英文条目不含中文字符。

## 校验

`python scripts/refresh_metrics.py` -> 179/179；`python scripts/build.py` -> 16 个生成文件、179 个项目、5 语；`python -m unittest discover -s tests` -> Ran 22 tests, OK；`python scripts/build.py --check` 幂等。
