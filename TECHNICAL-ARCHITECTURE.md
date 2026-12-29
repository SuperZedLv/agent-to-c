# 统一 Agent SaaS 技术架构 V1.0

## 总体结构
产品体验层（10 个独立产品）→ SaaS 公共层（身份、空间、订阅、积分、订单、任务、通知、文件、审计、运营）→ Agent 运行层（Agent Registry、编排、工具、记忆、重试/超时/取消/确认）→ 模型接入层（BEST TOKEN API）→ 基础设施层。

## 技术选型建议
- 前端：Next.js、React、TypeScript。
- API：Python、FastAPI、Pydantic。
- Agent：原生工具调用为默认，复杂有状态流程按需 LangGraph。
- 数据：PostgreSQL；Redis 用于缓存、限流和队列；pgvector 按需。
- 文件：S3 兼容对象存储。
- 异步：可靠队列 + worker；确有长周期强恢复需求时再引入 Temporal。
- 部署：Docker Compose、GitHub Actions、Harbor、SSH/部署 Runner。
- 监控：OpenTelemetry、Prometheus、Grafana、集中日志。

## 服务边界
identity、workspace、agent-registry、run-orchestrator、model-gateway-adapter、tool-runtime、memory、billing、asset-service、notification、admin-analytics。初期采用模块化单体与独立业务服务的组合，避免过早微服务化。

## API 建议
统一前缀 /api/v1：POST /runs、GET /runs/{id}、GET /runs/{id}/steps、POST /runs/{id}/cancel、POST /runs/{id}/pause、POST /runs/{id}/resume、GET /runs/{id}/result、GET /runs/{id}/usage、GET /agents、GET /me/entitlements、GET /billing/balance、GET /health/live、GET /health/ready。创建任务需 Idempotency-Key；user/workspace 从认证上下文解析。

任务状态：PENDING → QUEUED → RUNNING →（可选 WAITING_USER_CONFIRMATION）→ COMPLETED/FAILED/CANCELLED/TIMED_OUT。状态迁移由服务端校验。

## 数据与账务
核心实体：users、sessions、workspaces、consents、agent_definitions、agent_versions、agent_runs、agent_run_steps、tool_invocations、model_requests、usage_records、assets、subscriptions、plans、entitlements、orders、payment_events、credit_accounts、credit_ledger、refunds、audit_logs。用户数据表必须有明确归属和访问策略。金额用 Decimal 或最小货币单位整数，禁止 float 直接结算。积分流水只追加，价格在任务创建时快照。

## 安全
密钥只放环境变量/Secret Manager；RBAC/ABAC、最小权限、限流、CSRF/XSS/SSRF 防护、文件扫描、日志脱敏。外部内容视为不可信输入；工具调用经策略校验。提供数据导出、删除、授权撤销。财务数据更严格控制；未经法务/隐私评估不接真实银行连接。

## 成本与部署
任务执行前估算资源、检查额度和预算；媒体任务按实际用量收费，不承诺无限量。重试幂等，失败退款可追踪。开发/测试/生产隔离；部署后 readiness 与 smoke test；生产破坏性迁移必须备份并获批准。