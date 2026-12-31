# Lifecycle 数据需求、口径与验收

依据：Lifecycle 业务数据看板 Brief v1.1（2026-12-28）。本文为结构化说明，实际取数须沿用日报 12/26 v3 与 FY27 月度拆分 Excel 最新版本。

## 1. 核心指标

| 指标 | 口径 | 展示与边界 |
|---|---|---|
| AB2（主指标） | 买家日内去重；买家二次回复，采用日报 AB2 归因 | 日值、MTD 日均、达成率、趋势 |
| AB | 买家日内去重；有效询盘，采用日报 AB 归因 | AB 与 AB2 归因路径不同；组行不可相加至 headline |
| UV | Web + App；跨渠道组不去重 | 日值与趋势，按渠道、平台；不设目标判定 |
| MTD 累计 | 当月 1 日至数据日每日去重数之和 | 不是整个期间去重 |
| MTD 日均 | MTD 累计 ÷ 已到数据日自然日数 | 与月度日均目标对比 |
| 达成率 | 实际 MTD 日均 ÷ 当月日均目标 | ≥100% 达标；80%–<100% 接近；50%–<80% 有差距；<50% 显著差距 |
| 差值 | 实际 MTD 日均 − 当月日均目标 | 缺目标或实绩显示空值 |
| WoW | 当前日与前周同 weekday（d−7） | 变化率 =（当前−对比）÷ 对比；基数为零或缺失留空 |
| 八周同 weekday 带 | 使用日报已有判定带 | 带内/高于带/低于带 |
| AB2 forecast | 按渠道 P10/P50/P90、P(≥目标)，Lifecycle 合并预测 | P50/目标；渠道独立建模，P50 不可相加 |

12 月 Lifecycle 日均目标为 AB2 38.3、AB 40.6；FY27 末（2027-03）为 AB2 66、AB 106。12-25 会确定的 FY27 通道 AB2 目标为 Push 35、EDM 合规 15 / 不合规 25、WA 6；App UV 增幅 20%。渠道当月目标按 12-21 版 Excel，原表未提供。不能引用旧分月表或随意累加渠道目标。

## 2. 渠道归属及漏斗

| 渠道 | 日报归属 | 策略漏斗 |
|---|---|---|
| Lifecycle email (EDM) | email、hs_email、hs_automation | 发送 → 打开 → UV → AB → AB2 |
| Lifecycle push | push、push_notification | 发送 → UV → AB → AB2；无打开回传 |
| Lifecycle WhatsApp | 目前归 Other，独立日报行待加 | 发送 → 送达 → 已读 → AB → AB2（接入后） |

按 strategy-id、消息类型（营销/系统通知）、平台（Web/App）、数据日及渠道拆分。各阶段值、趋势、逐级比率和发送→AB2（AB2/发送）均须展示。AB、AB2 归因不同，逐级比率仅作归因观察；不能假设嵌套人群。分母为零或缺失、渠道不适用时显示空值。

## 3. 来源与状态

| 数据源 | 用途 | 状态 |
|---|---|---|
| Redshift / Redash adhoc ds1 | 数仓取数 | 待接入 |
| metrics_layer.active_buyers | AB/AB2、MTD 日均 | 日报已有；策略级归因待接 |
| metrics_layer.ga_user_metrics | UV | email 可用；Push UV 表待树伟确认 |
| ext_postgres.stg_push_send_log | Push 发送/批次核验 | 已有；Push UV 取数表待确认 |
| 日报 §5.5 / HubSpot | EDM 发送、打开 | 已可用，策略映射待对齐 |
| strategy-id | 策略漏斗、消息类型拆分 | 11-27 起有数，历史不可回填 |
| FY27 月度拆分 Excel（12-21） | 分月、分渠道目标 | Brief 已说明来源，原表待提供 |
| forecast | P10/P50/P90、达标概率 | 日报已有 |
| DE-3389 | AppsFlyer 当日 → 会话渠道 → GA4；AB2 继承 AB | Web/App 预演口径 preliminary，底表未部署 |
| WhatsApp | 发送/送达/已读、AB、AB2 | 暂归 Other，独立行待接 |

## 4. 归因风险与限制

1. UC-1068 自引用事故（12-22 14:53 起）：organic/referral 进入 direct；Direct/Organic 合并读数；UTM（含 email）不受影响。
2. UC-959：Push AB2 归因缺陷，可能与 UV 背离，不影响总量。
3. UC-554：Push UV 随发送批次波动，需用 send log 核验。
4. GA4 processed 缺口仅影响 campaign 级；12-23 口径变更前后不直接比较。
5. WhatsApp 归 Other，日报 0 为占位；不能用来判断业绩。
6. 圈选量不等于发送量；共用人群不累加。

## 5. 接口字段建议

[daily-metrics-template.csv](daily-metrics-template.csv) 为后续字段设计，非最终数据库结构。粒度为数据日 × 统计层级 × 渠道 × 策略 ID × 消息类型 × 平台。TOTAL、CHANNEL、STRATEGY 各层独立取数；TOTAL 不能由下层求和。ALL 表示全量维度，空指标为空，真实零须有源记录。source_version 标记归因版本，data_status 标记 verified、preliminary、pending。

[forecast-target-template.csv](forecast-target-template.csv) 建议按月份、渠道、指标、目标版本存放月目标与预测；合并预测单独记录；达标概率为 0–1。目标与预测源由业务确认。

## 6. 时间与验收

- 每日更新一次，随 T+2 日报；默认最新数据日。任意单日切换、单日及 MTD 累计/日均，默认前周同 weekday，可切目标或关闭对比。
- 趋势弹窗支持近 7/14/28 天及本月，90 天待确认。
- 验收要求：AB/AB2 与日报对齐、每项指标有数或解释缺口、趋势可调区间、渠道到策略下钻、口径可见、日更自动跑通且不手工同步 Excel。
- 后续通知：渠道 AB2 完成度及判定档、策略上线/实验启停、策略×渠道×实验日/周报（含风险）。
- 当前 HTML 是离线原型，未连接数据库、未配置自动更新、无真实策略级日实绩。
