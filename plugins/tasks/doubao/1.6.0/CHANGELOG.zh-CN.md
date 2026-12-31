---
changelogVersion: 1
plugin: "doubao"
version: "1.6.0"
locale: "zh-CN"
---
# Changelog

## [1.6.0]

### Added

- 新增 Seedance 2.5 Flash、2.6 和 2.6 Flash。视频时长可设为 4 到 30 秒，也可以交给模型决定。自动时长按 30 秒预扣。
- Seedance 2.5 和 2.6 支持生成 4K 视频。2.5 Flash 最高支持 720p，2.6 Flash 最高支持 1080p。
- 支持使用 BytePlus 的 Dreamina Seedance 和 Dola Seedream 模型名生成视频和图片。
- Seedream 5.5 自定义尺寸最高支持 829.44 万像素。超过 463 万像素的输出图片可以按张加收差价。

### Fixed

- 使用 OpenAI Images 接口时，图片响应会保留方舟返回的图层信息。

### Migration

- 启用新增视频模型或 Seedance 2.5 的 4K 档位前，请设置对应价格，分别核对有、无参考视频的费率。
- 如果 Seedream 5.5 超过 2K 的图片需要加价，请在计费表达式中加入 `images_above_2k`。这些图片已计入 `images_above_1_5k`，只需填写两档单价之差。
