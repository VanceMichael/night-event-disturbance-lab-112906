# 夜间临展声环境许可与居民异常回覆

本项目的资料台提供演练使用的合成记录。源记录按各提供方原样保留。

使用 Node.js 22，无 npm 第三方依赖。执行 `npm test` 检查记录结构和资料接口，执行 `npm start` 在本地启动资料台。
默认监听本机 8090 端口，可用环境变量 `PORT` 改端口。向根路径或 `/records` 发送 GET 可查可用资料名称，`/records/<名称>` 返回该类原始记录的 JSON 数组。

## 来源记录

- `data/limits.json`。场地方公布组合权，单位为演练扰动等级额度。字段为 `id`, `area`, `from`, `until`, `capacity`, `reserved`。
- `data/segments.json`。主办方对夜间段申报的实际影响区和所需等级。字段为 `id`, `producer`, `area`, `from`, `until`, `intensity`, `kind`。
- `data/reports.json`。居民反馈与现场观察来自独立来源。字段为 `id`, `area`, `source`, `from`, `until`, `revision`, `kind`。
- `data/receipts.json`。主办方报告实际活动与整改措施。字段为 `id`, `segment`, `at`, `kind`, `applied`。`segment` 引用 `segments` 的记录标识。
- `data/contact-choices.json`。居民提交可用于某次回覆的渠道版本，locator 为合成引用。字段为 `id`, `resident`, `since`, `channel`, `locator`, `active`。
- `data/observations.json`。复查员提交的地点、起止时间和实际观测的节目，可空表示尚不能归因。字段为 `id`, `report`, `segment`, `from`, `until`, `finding`, `at`。`report` 引用 `reports` 的记录标识。
- `data/response-notes.json`。值班方和居民回传的联系动作，delivered 与 acknowledged 分别表示渠道送达和本人确认。字段为 `id`, `report`, `choice`, `from`, `verb`, `observed`, `reported`。`report` 引用 `reports` 的记录标识。`choice` 引用 `contact-choices` 的记录标识。

`id` 是资料台记录标识。业务系统的编号和回执序号按各来源声明的范围解释。
