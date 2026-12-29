# AI Life｜个人生活管家 PRD

**用户**：忙碌个人、自由职业者、学生。**价值**：把自然语言计划转成可执行、可提醒、可复盘的任务。

## MVP
任务收集和自然语言日期抽取；子任务拆解/优先级；日周月日历；提醒与重复任务；每日/每周回顾；日历/邮箱连接器（必须授权）。外部写入、邀请、删除需确认。

## 主流程
输入目标→必要时澄清→生成可编辑计划→用户确认→保存/提醒→跟踪→回顾。

## 页面/数据
今日工作台、收件箱、日历、任务详情、回顾、连接器、账户。tasks、task_steps、task_dependencies、calendar_events、reminders、reviews、preferences、external_connections。

## Agent工具
create/update/list_task、schedule_reminder、summarize_day。时区明确；日期含糊要问；撤销授权后停止访问。

## 验收
跨会话保存；重复提醒不重复发送；计划可编辑；未授权不读取外部日历；删除和导出有效。
