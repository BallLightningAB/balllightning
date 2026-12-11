# December 11 dependency PR review

## PR #65 updates the application and build dependencies

- The original PR failed its audit on `ws`. An audit of `main` reported five advisories in development dependencies. Dependabot had two open alerts and had failed to update `cross-spawn` automatically. GitHub reported zero open secret-scanning or code-scanning alerts.
- Keep Biome 2.5.14 and Ultracite 7.8.3. Biome 2.6.10 cannot read the old rule name in the repo or the proposed Ultracite 7.12.4 preset. Running the newer preset with the compatible Biome version also introduces widespread source reformatting and new lint errors.
- Accept the other ten updates and raise pnpm's transitive version floors. The lockfile resolves `cross-spawn` 7.1.2, `minimatch` 11.0.12, and `ws` 8.23.2. The full audit passes at the low threshold with zero exceptions.
- Frozen install, Paraglide compilation, parity for 393 keys and placeholders in en/sv/de/fr, all 11 Vitest tests, formatting, lint, typecheck, and the production build passed. The built SSR smoke test passed all 52 routes, including language precedence, localized metadata, canonical URLs, alternates, and internal links.
- Chromium switched languages on the privacy page while preserving its path and query string. Consent withdrawal persisted across locale changes, and Swedish mobile settings fit the viewport.
- The updated head `8f1b43f` passed [CI](https://github.com/BallLightningAB/balllightning/actions/runs/48875452753) and [Gitleaks](https://github.com/BallLightningAB/balllightning/actions/runs/48875452734). GitHub recorded zero Gitleaks results in SARIF analysis 2379055979.
- The authenticated Vercel preview passed all 52 routes at 21:06:35 and 21:09:06 UTC, 150 seconds apart. Both passes confirmed `Cache-Control: no-store` on localized HTML and four permanent Swedish redirects. The preview also passed the Chromium language and consent checks.
- PR #65 merged as `45b882e`. Main CI and Gitleaks passed, and GitHub recorded SARIF analysis 2379149650 with zero results. Vercel production deployment 8483401973 served the public domain. [Main CI](https://github.com/BallLightningAB/balllightning/actions/runs/48877621042) · [Gitleaks](https://github.com/BallLightningAB/balllightning/actions/runs/48877620988)
- The public site passed all 52 localization routes at 21:19:02 and 21:21:27 UTC, 145 seconds apart. Both passes confirmed the no-store headers and four permanent Swedish redirects. Mobile Chromium confirmed Swedish privacy settings, persisted analytics rejection, and no analytics requests.
- Dependabot automatically marked alerts 62 and 64 fixed. GitHub reported zero open dependency, secret-scanning, or code-scanning alerts after #65 deployed. [Repository security](https://github.com/BallLightningAB/balllightning/security)

The security fixes address the three current [cross-spawn advisories](https://github.com/moxystudio/node-cross-spawn/security/advisories), the [ws advisory](https://github.com/advisories/GHSA-37g9-w4hg-h9qr), and the [minimatch advisory](https://github.com/advisories/GHSA-3924-r96c-gp9w).

## PR #64 updates the SARIF upload action

- The workflow updates `github/codeql-action/upload-sarif` to v4.39.5. The original scan uploaded a report with zero results, while application CI failed on the vulnerable dependency tree in `main`. [CodeQL Action release](https://github.com/github/codeql-action/releases/tag/v4.39.5)
- The first validated head `7db2969` passed CI and uploaded Gitleaks SARIF analysis 2379125169 with zero results. Its authenticated preview passed all 52 localized routes, cache headers, and four Swedish redirects. [CI](https://github.com/BallLightningAB/balllightning/actions/runs/48877052319) · [Gitleaks](https://github.com/BallLightningAB/balllightning/actions/runs/48877054494)
- Rebased #64 onto `45b882e` after the two production checks for #65. The rebase preserved the tested tree. The workflow keeps blocking Gitleaks and uploading `results.sarif` with the same permissions.
- The rebased checkout passed the frozen install, full audit, localization parity, 11 Vitest tests, formatting, lint, typecheck, and production build. [PR checks](https://github.com/BallLightningAB/balllightning/pull/64/checks) · [Production deployments](https://github.com/BallLightningAB/balllightning/deployments)
