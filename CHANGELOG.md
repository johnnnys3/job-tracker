# Changelog

All notable changes are documented here. Format based on
[Keep a Changelog](https://keepachangelog.com/).

## [Unreleased]

### Added
- GitHub Actions CI for frontend (lint, smoke tests, build) and backend (Jest, build).
- ESLint configuration (`next/core-web-vitals`).
- Pull request and issue templates, `CONTRIBUTING.md`.

### Changed
- Repository renamed from `JOB-TRACKER` to `job-tracker`.
- README: updated clone URL, added CI, testing and contributing sections.

### Fixed
- Escaped unescaped quotes in JSX text so `next lint` passes.
