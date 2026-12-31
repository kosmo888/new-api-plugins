---
changelogVersion: 1
plugin: "google"
version: "1.2.1"
locale: "zh-CN"
---
# Changelog

## [1.2.1]

### Fixed

- 通过网关视频接口调用 Veo 时，插件现在向 Gemini 发送 `sampleCount: 1`。原先使用的 `numberOfVideos` 可能导致 Gemini 拒绝请求。
