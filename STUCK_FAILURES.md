# STUCK_FAILURES.md

*Written by Sentinel — BLOCK-tier violations.*

## [BLOCK] P0-hardcoded-local-path
- **Location:** `.github/PULL_REQUEST_TEMPLATE.md:24`
- **Detail:** pattern matched: (`C:\Users\...`, `/home/<user>/...`)
- **Fix hint:** Replace absolute paths with relative paths, config-driven roots, or environment variables. Use candidate-root discovery for data snapshots.

- **Source:** lessons.md#code-quality
- **When:** 2026-05-28T08:28:31.100731+00:00

## [BLOCK] P0-hardcoded-local-path
- **Location:** `CONTRIBUTING.md:48`
- **Detail:** pattern matched: - [ ] No hardcoded local paths (`C:\Users\...`, `/home/<user>/...`) in
- **Fix hint:** Replace absolute paths with relative paths, config-driven roots, or environment variables. Use candidate-root discovery for data snapshots.

- **Source:** lessons.md#code-quality
- **When:** 2026-05-28T08:28:31.218738+00:00
