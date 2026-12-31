---
changelogVersion: 1
plugin: "alibaba"
version: "1.7.0"
locale: "zh-CN"
---
# Changelog

## [1.7.0]

### Added

- 支持用 `qwen-image-3.5` 生成和编辑图片。单次请求最多可以带 10 张参考图，`n` 最多可设为 6。
- 图片请求支持向百炼转发 `consistent_edit` 和 `force_rgba`。

### Migration

- 启用 `qwen-image-3.5` 前，请分别设置 1K、2K 输出图片单价和输入图片单价。结算以百炼返回的输出档位和输入图片张数为准。
