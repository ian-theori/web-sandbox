# Changelog

All notable changes to this project are listed here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.3.1] - 2026-12-21

### Changed

- Second test page: set Google consent mode defaults to denied before any Google tag, and mark the fake GA4 tag as statistics so it does not run until the visitor allows statistics. This follows the banner vendor's setup guide, so the two banners are compared with both set up as intended.

## [0.3.0] - 2026-12-21

### Added

- Second test page at `site/b/index.html` with a different consent banner, served at `/web-sandbox/b/`. It loads the same fake GA4 tag, so the two banners can be compared under the same conditions.
- The second page binds its buttons in script instead of inline `onclick` handlers.

### Changed

- README lists the second page; `.gitignore` excludes local tool folders (`.claude/`).

## [0.2.0] - 2026-12-17

### Added

- Consent banner snippet at the top of `<head>`, before the GA4 tag: a pre-consent tracker blocker and the banner loader.
- "Cookie settings" button in the footer that reopens the visitor's consent preferences.

## [0.1.0] - 2026-12-17

### Added

- Test page at `site/index.html` for checking a cookie consent banner.
- Fake GA4 tag with a measurement ID that does not exist, to check whether trackers are blocked before consent.
- On-page list of current cookies, refreshed every 2 seconds.
- GitHub Actions workflow that deploys `site/` to GitHub Pages when a release is published.

[Unreleased]: https://github.com/ian-theori/web-sandbox/compare/v0.3.1...HEAD
[0.3.1]: https://github.com/ian-theori/web-sandbox/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/ian-theori/web-sandbox/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/ian-theori/web-sandbox/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/ian-theori/web-sandbox/releases/tag/v0.1.0
