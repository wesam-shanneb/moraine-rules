# moraine-rules

Site-reading rules for the Moraine browser extension (data only, no code).

`config.json` tells the extension how each AI site lays out its chat: where the messages are, who said what, where the message box and file input are. The extension ships with a built-in copy and, from version 1.4.0, fetches this file from the `main` branch about twice a day (`raw.githubusercontent.com/wesam-shanneb/moraine-rules/main/config.json`). A copy is used only if it validates and its `version` is newer than the built-in one, so a site that changes its page can be repaired here without a new extension release.

Rules:
- Bump `version` (date-based, e.g. `2026.12.04.2`) on every change, or installed copies ignore it.
- A new site also needs the extension's manifest to list its host, so sites are added in releases; this file can only repair sites the extension already runs on.
- Keep the file under 200 KB and valid against the extension's `validateConfig` (schema 1, every platform has `name`, `hosts`, `read.strategies`, `drop`).

`privacy.html` is the extension's privacy policy page.
