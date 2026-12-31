# Visable Lifecycle 业务数据看板

> 私有内部项目 · 截至 2026-12-31 · 当前为离线前端原型，未连接数仓、未启用自动日更。

## 1. 项目目的

面向 Visable Lifecycle 业务运营与管理团队的多渠道监控看板，覆盖 **Push、EDM、WhatsApp**。以 AB2 为首要指标，结合 AB、UV、发送量及通道特有的中间指标，从全局目标追踪到渠道、策略 ID、消息类型和实验。

管理层使用看板回答三项问题：当月目标完成多少、距离目标差多少、哪个渠道或策略需要重点关注。运营团队按数据日、渠道、策略、类型和平台下钻，查看单日表现、MTD、前周同星期比较及趋势。

## 2. 查看方式

下载 [Visable-Strategy-v2.html](Visable-Strategy-v2.html)，直接用浏览器打开，无需安装依赖。当前 HTML 包含参考快照，缺失指标显示 —，不补造实际数据。正式数值以日报验收为准。

## 3. 项目文件

| 文件 | 用途 |
|---|---|
| [Lifecycle-Dashboard-Brief-v1.1.docx](Lifecycle-Dashboard-Brief-v1.1.docx) | 用户提供的 2026-12-28 原始需求，12-29 交接 |
| [push-strategy-catalog.csv](push-strategy-catalog.csv) | Push 清单逐行结构化整理，16 条内容配置、14 个 ID |
| [STRATEGY-CATALOG.md](STRATEGY-CATALOG.md) | 策略状态、场景、频控与待补内容 |
| [METRIC-DICTIONARY.md](METRIC-DICTIONARY.md) | Brief 数据需求、口径、数据源和风险 |
| [metric-requirements.csv](metric-requirements.csv) | 机器可读取数需求清单 |
| [daily-metrics-template.csv](daily-metrics-template.csv) | 后续每日接入字段模板，仅表头 |
| [forecast-target-template.csv](forecast-target-template.csv) | 目标、预测输入字段模板 |

本次范围仅为原始 Brief v1.1 和用户提供的 Push 策略表。此前的生命周期 PRD、EDM 方案不纳入仓库，也不作为策略现状依据。原始截图见 [用户提供的 Push 清单](https://chatgpt.com/library?file_id=libfile_1cb368e89b708191b532eeba6e696bab&account_id=personal)（需相应 ChatGPT 文件权限）。

## 4. 当前渠道进展

| 渠道 | 策略配置 | 业务数据 |
|---|---|---|
| Push | 14 个 ID / 16 条配置；8 已上线、5 未上线、1 待确认 | 渠道概览有参考值，策略级日实绩待接；UV 表与归因需确认 |
| EDM | 具体策略 ID、场景、上线日期待补 | Brief 已列发送、打开、UV、AB、AB2 需求 |
| WhatsApp | 具体策略待补 | 日报暂归 Other，显示 0 为占位；独立归因待接 |

圈选量为 12-29 近 14 天参考规模，不能当作发送或转化人数；共用池、共用 ID 不重复累加。

## 5. 核心口径

- AB、AB2 按买家日去重，归因路径不同；总览独立取数，不能加总渠道/策略行。
- UV 为 Web + App，跨渠道组不去重，不设目标判定。
- MTD 日均为当月 1 日至数据日每日去重人数之和除以自然日数。
- 12 月日均目标 AB2 38.3、AB 40.6；FY27 末（2027-03）AB2 66、AB 106。
- EDM：发送 → 打开 → UV → AB → AB2；Push：发送 → UV → AB → AB2；WhatsApp：发送 → 送达 → 已读 → AB → AB2。
- 预测须独立按渠道建模，合并预测的 P50 不能由渠道 P50 相加代替。

## 6. 后续接入

当前仅前端原型、业务资料和接口字段建议，未连接 Redshift、Redash、HubSpot。后续按确认的 SQL 和真实字段，通过只读服务端接口每日同步 T+2 聚合数据。不要提交数据库账号、API 密钥、买家邮箱或买家明细。仓库保持私有。

优先事项：补齐 EDM 与 WA 策略；确认 Push UV 表、AB/AB2 策略归因、WA 独立日报行；接入 FY27 月度拆分、forecast 与八周同 weekday 带；核对 11-27 起策略级数据；最后验收自动日更及日/周报。
