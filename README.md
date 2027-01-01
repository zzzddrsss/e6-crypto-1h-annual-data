# e6-crypto-1h-annual-data — E6 加密 1H 年度基底只读产物

E6（加密 1H，`market=crypto_1h`）年度基底与每日/盘中增量的**只读研究产物**。
本仓只放聚合后的研究产物，不含代码、原始行情或模型权重。

- `latest.json`：**正式日更**指针（`engine=E6` / `engine_version=e6_annual_v1` / `as_of` /
  `last_bar_open_utc` / `data_cutoff` / `next_update_at` / `file` / `bytes` / `sha256` /
  `spec_id` / `base_policy_id` / `calc_version` / `rule_fingerprint` / `variables_sha256` /
  `frozen_basis`）
- `daily/<YYYYMMDD>.json`：正式日更产物（当日 23:00 UTC 已收盘 1h bar 的全池预测；
  另含 `day_signal_summary` / `day_signals`：同一冻结基底/门槛对 as_of UTC 日 00:00–23:00
  全部 24 根已收盘 1h bar 的官方信号扫描，用于补足 23:00 单根采样盲区，不改冻结门槛）
- `manifest.json`：历史正式日产物索引（含 sha256），用于版本核对与回溯（不再按天数裁剪）
- 历史归档：旧日期正式日产物、盘中快照与年度变量版本在每次发布后自动移入公开归档仓
  `zzzddrsss/json-data`（`e6-crypto-1h-annual-data/<原相对路径>`）永久保存；
  本仓 `daily/`、`intraday/snapshots/`、`variables/` 只保留最新一份
- `daily/<YYYYMMDD>.json` 的 `dimensions` 块（维度契约 `crypto_1h_market_v2`）：
  `cs`（逐标的横截面维）/ `market`（E4 风格标量维）/ `own_ref`（逐标的自特征，
  `is_feature=true`）/ `caliber`（口径指纹，供端上白名单）；`rows[].action/side/H`
  仅为参照（`decision_is_reference=true`），结论由端上按口径自算
- `annual_variables.json` / `variables/`：年度变量（2020–2024 复用旧 run=100；
  2025/2026 为 1h 拆分配置=20；2025/2026 合并结果已就绪并纳入，2025 main 不可估如实记录）
- `frozen_base/latest.json` + `frozen_base/e6_frozen_basis_v1.json`：E6 冻结基底
  （2026 BALANCED 屏障、δ=0.05/ρ=0.5/κ=2.0、2026 BALANCED 模型包、离场默认固定持有
  到 H∈{4,6} 根收盘/最晚第 6 根；1H 不设固定百分比硬止损）
- `intraday/latest.json` + `intraday/manifest.json` + `intraday/snapshots/`：**盘中刷新**
  （每 4 小时 :05 UTC 拉取最新已收盘 1h bar，复用同一冻结基底/模型包，只更新行情与展示，
  不重建年度基底，不改正式 `latest.json` / `daily/` / `manifest.json`）

## 24 小时盲区处理

- 正式发布每日 UTC 00:05（北京时间 08:05，加密日线收盘 00:00 UTC 后 5 分钟）一次（与 E7 同一时间、独立仓库/工作流）：一次补齐上一完整 UTC 日
  全部 24 根 1h bar 并写清 `data_cutoff`（最后已收盘 bar 收盘时间）与 `next_update_at`
  （下一次正式更新时间）。
- 盘中刷新每 4 小时 :05 UTC 一次：只拉取新增已收盘 1h bar，追加滚动 bar 状态并出一份
  `intraday/` 快照，界面同时展示正式截止/下次正式更新与盘中截止/下次盘中刷新。
- 极端情况：漏跑/延迟在 bar 状态允许范围内自动补多根并记录 `backfilled_hours`；
  超过补洞上限或输入缺口显式失败，不伪造；`workflow_dispatch` 可按 `as_of` 手动补跑；
  盘中快照晚于 `next_update_at` + 15 分钟判 stale（4 小时刷新节奏下约 4h20m 后），界面回退展示正式产物并标注。

## 消费与缓存失效

- 端上读取顺序：本机 data root → `raw.githubusercontent.com` → `cdn.jsdelivr.net`
  → `gcore.jsdelivr.net` → 本地缓存回退（`webui/core/crypto_1h_annual_client.py`）。
- 任一指纹（`engine` / `engine_version` / `spec_id` / `base_policy_id` / `calc_version` /
  `variables_sha256` / `rule_fingerprint` / `as_of` / `data_cutoff`）不一致即拒绝候选。
- 正式产物 `as_of` 滞后 > 1 天或超过 `next_update_at` + 2h → `stale`：
  `usable_for_signal=false`，仍可展示最近可读产物，不出新信号。
- 离场证据（开发期暴露，不宣称统计显著）：固定持有 +53.70bp/笔 vs 路径屏障 +18.47bp/笔
  （差 +35.23bp，双 95% CI 为正；2024 年 -21.56→+13.74）；1H 不设固定百分比硬止损，
  只保留「预测交易段内离场、最晚第 6 根收盘」这一种收口。
- 证据口径：**development_exposed / research_only / accepted=false**；不自动下单。
