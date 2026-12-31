changelogVersion: 1
plugin: "typesafe"
version: "1.3.2"
locale: "zh-CN"
---
# 更新日志

## [1.3.2]

### 修复

- 渠道模型映射现在同时兼容历史客户端别名和已声明的 Jev 模型。渠道显式配置了模型映射时，即使客户端别名不在 Jev 模型列表中，任务请求也会被接受；未配置映射的未知模型仍会被拒绝。
- 早期 TypeSafe 部署使用的历史模型名（`jev`、`clef:27b`、`clef-2:35b-a3b`、`clef-2`、`clef-flash`、`clef-omni`、`clef` 以及 `@cf/cloudflare/clef*`）已重新加入 `models`，升级后已有渠道可以继续工作。

### 迁移

- 由于 1.3.0 的转发路由会服务 TypeSafe 渠道上的所有模型，New API 会把 TypeSafe 任务模型视为转发模型。升级已有渠道时，请为插件配置单独的任务价格（`billing_setting.plugin_billing_expr`，键为 `typesafe::<模型名>`），使用插件的 `input_tokens` 用量，例如 `u("input_tokens") * 0.042 / 1000000`。
