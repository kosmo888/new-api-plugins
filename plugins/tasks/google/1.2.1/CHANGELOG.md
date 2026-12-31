---
changelogVersion: 1
plugin: "google"
version: "1.2.1"
locale: "en"
translations:
  zh-CN: "CHANGELOG.zh-CN.md"
---
# Changelog

## [1.2.1]

### Fixed

- Veo requests converted from the gateway’s video API now send `sampleCount: 1` to Gemini. The plugin previously set `numberOfVideos`, which could cause Gemini to reject the request.
