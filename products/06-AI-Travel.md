# AI Travel｜旅行规划 Agent PRD

**用户**：自由行旅客。**价值**：按日期、预算和偏好生成可编辑行程。

## MVP
目的地/日期/人数/预算/偏好；景点研究；每日行程和交通衔接；地图路线；预算估算；营业时间/天气（需实时来源）；修改/分享/导出；预订跳转。

## 主流程
输入条件→候选行程→地理和时间校验→用户编辑→地图查看→导出/预订跳转→旅途调整。

## 数据
trips、travelers、trip_preferences、itinerary_days、itinerary_items、places、routes、budget_items、booking_links。

## 验收
地图点与行程一致；时间安排可行；预算口径清楚；实时信息带更新时间；没有供应商确认凭证不得声称预订成功。
