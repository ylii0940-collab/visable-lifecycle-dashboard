# 当前策略清单

来源为用户提供的 Push 策略截图（12-29 近 14 天圈选参考）。16 条内容配置对应 14 个不同策略 ID，其中 8 个 ID 已上线（10 条配置），5 个未上线，1 个状态待确认。原表写「无」记为待确认；未上线 ID 部分是拟定命名，需要技术注册确认。

| 状态 | 策略 ID | 场景 | 内容 / 备注 |
|---|---|---|---|
| 已上线 | pn_mkt_prod_reactivation | 全量再激活 | 全站热销品推荐 |
| 已上线 | pn_mkt_rfq_reactivation | 全量再激活 | RFQ 功能推荐 |
| 已上线 | pn_mkt_prod_search_active | S1 搜索 | Top10 行业推荐（AB）与个性化推荐，同 ID 两版本 |
| 已上线 | pn_mkt_rfq_search_active | S1 搜索 | RFQ 表单，T+24h |
| 已上线 | pn_mkt_prod_browse_active | S1 浏览 | 个性化推荐，T+1h |
| 已上线 | pn_mkt_rfq_browse_active | S1 浏览 | RFQ 表单，T+24h |
| 已上线 | pn_mkt_prod_ab_pause | S2 询盘待提交 | 系统通知（续填提醒 AB 实验）与营销推荐，同 ID 两版本 |
| 已上线 | conversation | S5 Buyer No Reply | 卖家已回、买家未回，CNS 直发 |
| 未上线 | pn_mkt_prod_browse_abandon | Browse Abandonment | 看过详情无 AB、无 Contact Click；浏览轨承接 |
| 未上线 | pn_sys_rfq_failure | RFQ Failure | 审核或匹配失败，系统通知 |
| 未上线 | pn_mkt_prod_conversion_3h | S4 等待卖家回复 | 个性化推荐，预计 1 月初、特殊 hold |
| 未上线 | pn_mkt_new_supplier_update | New Supplier Update | 历史品类偏好，新供应商推荐 |
| 未上线 | pn_mkt_buyer_returning | Returning Buyer | 长间隔回访，回归需求支持 |
| 待确认 | pn_mkt_onboard_welcome | Welcome | L1 新注册未激活，原表状态「无」 |

逐版本内容、圈选量、频率、发送时点、优先级见 [push-strategy-catalog.csv](push-strategy-catalog.csv)。

## 业务规则

- strategy_id 是策略级主键；config_key 是本次整理为区分同 ID 内容版本而设的本地键，不是实际实验 ID。
- 营销消息仅订阅可发；系统通知按原表免订阅可发，但仍须符合渠道实际授权及合规要求。
- 营销频控每人每日 ≤2、每周 ≤3。全量再激活每周 1 次，工作日当地 15:30，欧洲假日跳过。
- 搜索/浏览品搜 T+1h，RFQ T+24h；发送前排除成功 AB，共享触发池不相加。
- AB pause 两个版本分别为系统通知和营销；消息类型拆分须有真实版本标识，不能仅靠 ID 盲目拆分。
- EDM、WhatsApp 具体策略表尚未提供，不填写策略 ID 或上线状态。

## 上线后实绩

每条策略需取得日发送、适用的打开/送达/已读、UV、AB、AB2 及转化率。圈选人数与实际发送分开记录。未上线或数据缺失不显示为真实 0。策略数据从 2026-11-27 起可用，不回填此前历史。
