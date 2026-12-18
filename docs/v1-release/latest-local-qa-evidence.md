# Latest Local QA Evidence

Updated: 2026-12-19, Asia/Manila

This note records only the current privacy-safe V1 release-candidate verification state. Historical details live in [qa-history.md](qa-history.md), repeatable commands live in [release-candidate-runbook.md](release-candidate-runbook.md), and public-facing release changes live in [release-notes.md](release-notes.md).

## Current Checkpoint

- Release promotion: PR #129 merged `dev` to `main` as `97fb767d3c5e6358baa9e5b77e4cd3f3401f7166`; `dev` and `main` have matching trees at `99d8583e968c5d37c33e0e10b1da6de16595e8d6`.
- Dependency state: Next.js and `eslint-config-next` 16.5.3, React/React DOM 19.3.1, TypeScript 6.0.3, Tailwind CSS/PostCSS integration 4.3.5, Archiver 8.0.0, and Node.js 26. The migration kept `knip` at `^6.34.0`; ESLint remains 9.39.5 because the resolved Next.js ESLint plugins are not peer-compatible with ESLint 10.
- Automated result: `npm run verify:release` passed for the release promotion after the dependency batches; `npm audit --audit-level=moderate` reported zero vulnerabilities.
- Runtime result: local Node 26 production SSR returned HTTP 200 with zero `ExperimentalWarning: localStorage` lines. `https://aissistlab.vercel.app` returned HTTP 200 with all five required security headers.
- Current GitHub status: manual QA issue #3 was closed on 2026-07-07 after the three device/account gates were recorded as verified; the `v1.0.0` draft release was created from `main`.
- Manual freshness: the latest manual evidence is still dated 2026-07-07. Those device/account-backed checks were not rerun during the December dependency migration.
- Environment note: the privacy scan uses ripgrep bundled by `@vscode/ripgrep`, with a PATH-resolved `rg` fallback.

## Latest Commands

```bash
npm run verify:release
npm audit --audit-level=moderate
npm run cleanup:artifacts
npm run cleanup:project:dry-run
```

The release gate includes the documentation, privacy, dependency, and release-smoke checks. The production header set verified was `Strict-Transport-Security`, `Content-Security-Policy`, `X-Content-Type-Options`, `Referrer-Policy`, and `Permissions-Policy`.

## Automated Gate Coverage

- 170 test files
- lint
- production build
- production server smoke
- dependency audit
- local browser/API smoke
- safe button smoke
- manual QA helper auto smoke
- project cleanup dry-run preflight and postflight
- local artifact cleanup dry-run postflight
- asset usage audit
- documentation link audit
- dead-code audit
- unused-export audit
- diff whitespace check
- untracked release-text hygiene scan
- privacy scan

## Manual Gate Record

These checks remain manual or account-backed by design. Their latest recorded verification is 2026-07-07; the December 2026 dependency migration did not repeat them:

1. Native OS folder picker visibility.
2. Visible Claude login launch.
3. Real account-backed chat/auth.

Use the [release-candidate runbook manual QA section](release-candidate-runbook.md#manual-external-qa) for the device/account checks.
