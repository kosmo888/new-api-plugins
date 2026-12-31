changelogVersion: 1
plugin: "typesafe"
version: "1.3.2"
locale: "en"
translations:
  zh-CN: "CHANGELOG.zh-CN.md"
---
# Changelog

## [1.3.2]

### Fixed

- Channel model mappings now work for legacy client-facing aliases as well as declared Jev models. When a channel explicitly maps a model to another upstream model, the task request is accepted even if the client-facing alias is not one of the Jev model names; unknown models without a mapping are still rejected.
- Legacy model names from earlier TypeSafe deployments (`jev`, `clef:27b`, `clef-2:35b-a3b`, `clef-2`, `clef-flash`, `clef-omni`, `clef`, and the `@cf/cloudflare/clef*` names) are included in `models` so existing channels keep working after upgrading.

### Migration

- Because the 1.3.0 relay route serves every model on a TypeSafe channel, New API treats TypeSafe task models as relayed models. When upgrading an existing channel, configure a plugin-specific task price (`billing_setting.plugin_billing_expr`, key `typesafe::<model>`) using the plugin's `input_tokens` usage, for example `u("input_tokens") * 0.042 / 1000000`.
