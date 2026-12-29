# 2026-12-17 同步 OpenDesign TV 仓库更名

刷新全量指标时，`nexu-io/opendesign-tv` 的规范名已变为 `nexu-io/opentv`（旧地址仍可重定向），`build.validate()` 的 canonical 校验因此失败。按既有更名处理口径，仅同步：

- `data/projects.json`：`repo` 改为 `nexu-io/opentv`，其余文案、证据提交 `8826a725351dddf74ebdc11be02d9afbd91ad093` 与审核日期不变。
- `locales/{en,es,fr,hi}/entries.json`：条目键改为 `nexu-io/opentv`，文案不变。
- 名称仍为 OpenDesign TV；未重新核验功能或改写旧证据行号。

校验：`refresh_metrics.py` 159/159；`build.py` 16 个生成文件、159 个项目、5 语；`unittest` 22 tests OK；`build.py --check` 幂等。
