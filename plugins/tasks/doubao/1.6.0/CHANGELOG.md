---
changelogVersion: 1
plugin: "doubao"
version: "1.6.0"
locale: "en"
translations:
  zh-CN: "CHANGELOG.zh-CN.md"
---
# Changelog

## [1.6.0]

### Added

- Generate videos with Seedance 2.5 Flash, 2.6 and 2.6 Flash. Choose 4–30 seconds or let the model choose the duration. Automatic duration reserves up to 30 seconds.
- Seedance 2.5 and 2.6 support 4K video. Seedance 2.5 Flash supports up to 720p and 2.6 Flash up to 1080p.
- Use BytePlus model names for Dreamina Seedance videos and Dola Seedream images.
- Seedream 5.5 accepts custom dimensions up to 8,294,400 pixels. Outputs above 4,630,000 pixels can carry a per-image surcharge.

### Fixed

- Image responses keep the layer metadata returned by Ark when you use the OpenAI Images API.

### Migration

- Set prices for the new video models and the 4K tier on Seedance 2.5 before offering them. Check rates both with and without a reference video.
- To charge more for Seedream 5.5 images above 2K, add `images_above_2k` to the pricing expression. These images already count toward `images_above_1_5k`, so enter only the difference between the two rates.
