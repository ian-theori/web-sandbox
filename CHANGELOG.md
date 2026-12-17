# Changelog

All notable changes to this project are listed here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.1.0] - 2026-12-17

### Added

- Test page at `site/index.html` for checking a cookie consent banner.
- Fake GA4 tag with a measurement ID that does not exist, to check whether trackers are blocked before consent.
- On-page list of current cookies, refreshed every 2 seconds.
- GitHub Actions workflow that deploys `site/` to GitHub Pages when a release is published.

[Unreleased]: https://github.com/ian-theori/web-sandbox/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/ian-theori/web-sandbox/releases/tag/v0.1.0
