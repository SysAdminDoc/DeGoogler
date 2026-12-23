# Changelog

All notable changes to DeGoogler will be documented in this file.

## Unreleased

- Fixed: opening the site no longer deletes the offline copies of other sites hosted at the same address.

## [v0.1.2] 2026-10-09

- Fixed a plan-sync loop that could freeze the migration wizard as soon as it loaded. Browser Assistant imports and local checklist updates still sync.
- Added behavioral regression checks for plan messages and aligned the wizard version with the toolkit and offline cache.
- Corrected the hosting and offline ExifTool instructions. Removed the unused Pages workflow because the site deploys from `main`.

## [v0.1.1] - 2026-09-28

- Docs: Replaced the pasted PowerShell fetch-and-run install block (README and the GitHub Pages wizard) with a Download ZIP link, since the toolkit script and its core module have to stay in the same folder. Removed the two single-file raw-download buttons in favor of the same zip.

## [v0.1.0] - 2026-08-03

- Added: PowerShell Takeout converters for Keep Markdown, Fit Apple Health/TCX, Maps GeoJSON/GPX/KML, and Chat/Hangouts JSON exports.
- Added: Atomic progress checkpoints for long-running Takeout, Photos, and MBOX operations.
- Added: A non-UI toolkit core module and smoke tests for deterministic converter verification.
- Added: Bundled ExifTool 13.59 with its required support directory for offline photo metadata repair.
- Added: Photo metadata cascade, supplemental/truncated sidecar matching, Picasa `.ini` support, burst detection, and XMP fallback sidecars.
- Added: AES-GCM connected-service storage for the Browser Assistant, with migration from the previous local JSON format.
- Added: Shared migration-plan synchronization between the Web App and Browser Assistant plus toolkit plan validation.
- Added: `degoogler://` toolkit deep links and per-user protocol registration for opening a selected tool with a local path.
- Added: GitHub Pages deployment workflow and reproducible release-bundle builder with SHA-256 manifests.
- Added: Toolkit release-update checker and prompt that downloads only bundles verified against a published SHA-256 manifest.
- Added: Offline Web App progress dashboard with weekly migration snapshots and priority-category completion bars.
- Added: Reverse-mode email migration checklist for tracked and manually added services.
- Added: Web App localization selector with English, Spanish, German, and French shell/tracker translations.
- Added: Nginx-based Docker image for self-hosting the static Web App.
- Added: Thunderbird-based local Gmail archive migration step for destinations without direct MBOX import.

## [v0.0.1]

- Added: Add @updateURL and @downloadURL to userscripts
- Added: Add documentation link to README
- Added: Add files via upload
- Added: Add files via upload
- Added: Add files via upload
- Changed: Update README.md
- Added: Add files via upload
- Added: Add files via upload
- Added: Add files via upload

## Roadmap archive — 2026-08-10 — ROADMAP.md

<details>
<summary>Original roadmap snapshot</summary>

```markdown
# DeGoogler Roadmap

Three-part migration toolkit: React wizard, PowerShell WPF data processor, Tampermonkey browser assistant. Tracks work beyond v0.1.0.
```

</details>
