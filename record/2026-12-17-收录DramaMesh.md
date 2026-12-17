# 2026-12-17 收录 DramaMesh

新增开源 AI 短剧 / 漫剧制作工作台 <https://github.com/Zoybzo/drama-mesh>，分类「视频编辑器与制作工作台」(`workbenches`)、`scope: core`，证据固定提交 `7f5226b77a7474dcaf88ce5c57ce31b6b494a1b3`。

## 核验要点（取自固定提交的 README 与 LICENSE）

- Web 全链路短剧 / 漫剧生产工作台，支持零配置局域网多人实时协作（自动探测局域网 IPv4、离线二维码开房、5 角色分工与服务端软锁）（README.md L9、L86）。
- 内置 15 条确定性质量门控、多 Agent 剧组指挥台、2D 走位画布、无限画布节点视图、对标拉片分析及 FFmpeg 1080p 成片导出（README.md L98）。
- 运行环境需要 Node.js 23+（内置 `node:sqlite`）与 pnpm，MP4/运镜视频渲染依赖本机 FFmpeg；内置离线 Local Studio 引擎，外部模型 API 需自行配置密钥（README.md L201）。
- 仓库根 `LICENSE` 为标准 MIT 协议（`Copyright (c) 2026 DramaMesh Contributors`）（README.md L341）。

## 校验

已同步更新 `data/projects.json`、`data/metrics.json` 与四语 `locales/{en,es,fr,hi}/entries.json`，运行 `python3 scripts/build.py`、`python3 -m unittest discover -s tests -v` 与 `python3 scripts/build.py --check`。
