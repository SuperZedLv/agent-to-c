# 商业化与 BT 积分计费

## 收入模式
免费体验 + 单品会员订阅（月/年）+ BT 积分包。单品会员与组合会员并存；组合套餐应在单品留存和单位经济验证后推出。

## 定价假设（非正式报价）
AI Life ¥15–39/月；AI Tutor ¥19–59/月；AI Career ¥29–99/月或服务包；AI Shopping 免费基础版+会员/联盟收入；AI Travel ¥9–39/次或会员/佣金；AI Finance ¥12–39/月；AI Speaking ¥19–69/月；AI Creator ¥29–99/月；AI Video 订阅+视频积分；AI Image 会员+图片积分。海外价格需单独研究购买力、税费、支付和消费者保护。

## BT 规则
BT 是内部计费单位，未经法律/财务评估不得宣传为现金或可提现资产。文本、图片、视频、语音分别计价。供应商成本、平台折扣、产品定价和用户权益分开记录。任务创建时冻结价格快照；预扣、结算、退款采用幂等流水。用户可查看用量、扣费和退款。

## 账务模型
plans、plan_entitlements、subscriptions、orders、payment_events、credit_accounts、credit_ledger、usage_records、price_versions、refunds、receipts。记录 user_id、product_id、run_id、entry_type、amount、unit、balance_after、price_version、idempotency_key、created_at。余额由流水汇总或受控快照维护，前端不可修改。

## 支付与单位经济
支付 webhook 验签、事件去重、订单状态机和对账。覆盖取消、续费失败、退款、争议和到期降级。逐产品/任务统计模型成本、存储带宽、第三方 API、支付费用、实收、折扣、退款、税费和毛利。重点防止低价订阅被高成本媒体任务套利。

## 商业实验
验证免费转付费、首次价值时间、任务完成率、续费、积分包复购、退款率、单用户毛利和模型质量/成本偏好。价格调整保留版本与实验记录。