# December 11 dependency PR review

## PR #65 updates the application and build dependencies

- The original PR failed its audit on `ws`. An audit of `main` reported five advisories in development dependencies. Dependabot had two open alerts and had failed to update `cross-spawn` automatically. GitHub reported zero open secret-scanning or code-scanning alerts.
- Keep Biome 2.5.14 and Ultracite 7.8.3. Biome 2.6.10 cannot read the old rule name in the repo or the proposed Ultracite 7.12.4 preset. Running the newer preset with the compatible Biome version also introduces widespread source reformatting and new lint errors.
- Accept the other ten updates and raise pnpm's transitive version floors. The lockfile resolves `cross-spawn` 7.1.2, `minimatch` 11.0.12, and `ws` 8.23.2. The full audit passes at the low threshold with zero exceptions.
- Frozen install, Paraglide compilation, parity for 393 keys and placeholders in en/sv/de/fr, all 11 Vitest tests, formatting, lint, typecheck, and the production build passed. The built SSR smoke test passed all 52 routes, including language precedence, localized metadata, canonical URLs, alternates, and internal links.
- Chromium switched languages on the privacy page while preserving its path and query string. Consent withdrawal persisted across locale changes, and Swedish mobile settings fit the viewport.
- Check the pushed branch's CI, Gitleaks SARIF, and Vercel preview. Run the authenticated localization smoke test twice, with at least two minutes between runs, before rebasing #64.

The security fixes address the three current [cross-spawn advisories](https://github.com/moxystudio/node-cross-spawn/security/advisories), the [ws advisory](https://github.com/advisories/GHSA-37g9-w4hg-h9qr), and the [minimatch advisory](https://github.com/advisories/GHSA-3924-r96c-gp9w).

## PR #64 updates the SARIF upload action

- The proposed change updates `github/codeql-action/upload-sarif` to v4.39.5. The original run of Gitleaks uploaded an analysis with zero results. Its separate application CI failed on the vulnerable dependency tree in `main`. Rebase onto the verified #65 commit and check the new scan and preview before handing off both PRs. [CodeQL Action release](https://github.com/github/codeql-action/releases/tag/v4.39.5)
