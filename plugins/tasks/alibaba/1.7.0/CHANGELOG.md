---
changelogVersion: 1
plugin: "alibaba"
version: "1.7.0"
locale: "en"
translations:
  zh-CN: "CHANGELOG.zh-CN.md"
---
# Changelog

## [1.7.0]

### Added

- Generate and edit images with `qwen-image-3.5`. A request can include up to ten reference images and request up to six outputs with `n`.
- Image requests now forward `consistent_edit` and `force_rgba` to DashScope.

### Migration

- Before enabling `qwen-image-3.5`, set the 1K and 2K output prices and the input image price. Settlement uses the output tier and input count reported by DashScope.
