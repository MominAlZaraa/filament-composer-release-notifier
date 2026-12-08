# Changelog

All notable changes to this project will be documented in this file.

## 1.0.2 - 2026-12-08

### Security

- Publish Packagist-matching tag **`1.0.2`** (no `v` prefix) as a GitHub immutable release so Plumb can lock the Composer version tag.

## 1.0.1 - 2026-12-08

### Security

- Enabled **GitHub immutable releases** so the published release tag is locked after publish.

### Fixed

- **Lean Composer dist** — ensure `phpstan.neon` and other development-only files stay out of the Packagist archive via `.gitattributes` `export-ignore` (already configured; shipped in this release so Plumb re-scores the latest version).

## Unreleased

- README: banner + screenshots (absolute URLs), Filament plugin directory notes, informational / dev-environment messaging.
- `.github`: `plugin-banner.jpg` (2560×1440), `PLUGIN_INFO.json`, `AUTHOR.md`, `FUNDING.yml`, submission + banner guides.

## 1.0.0

- Packagist (default) or GitHub version sync, Filament resource & widget, login-triggered queue job, optional email report.
