# December 22 dependency review

[PR #67](https://github.com/BallLightningAB/balllightning/pull/67) was the only open PR. Its base already included main at `0876356`. There were no unresolved review threads or open GitHub security alerts.

- The [original CI run](https://github.com/BallLightningAB/balllightning/actions/runs/50751449382) failed because Biome 2.6.11 rejected `nursery.useSortedClasses`. Keep Biome 2.5.14 and Ultracite 7.8.3 together until the lint configuration and preset can migrate together. Accept the other 23 updates.
- A fresh audit found two denial-of-service advisories. The lockfile resolves [parse5](https://github.com/advisories/GHSA-wp8c-jm64-5g84) through jsdom at 8.1.1 and [postcss-selector-parser](https://github.com/advisories/GHSA-67xj-gfww-g738) through Tailwind Typography at 7.2.1. The full low-threshold audit passed without exceptions.
- The frozen install, Paraglide compilation, 393 keys and placeholders in en/sv/de/fr, 11 Vitest tests, formatting, lint, typecheck and production build passed. The built preview passed all 52 routes with conflicting language headers and cookies, including localized metadata, canonical URLs, alternates and internal links.
- PR #67 merged as `fcb0660`. [Main CI](https://github.com/BallLightningAB/balllightning/actions/runs/51172480876) and [Gitleaks](https://github.com/BallLightningAB/balllightning/actions/runs/51172481100) passed. Production passed 52 routes, cache headers and Swedish redirects twice, 145 seconds apart.

## Follow-up tooling migration for 0.2.8.26

- Upgrade to Biome 2.6.12 and Ultracite 8.4.1. Use the recommended preset and the renamed `nursery.useTailwindSortedClasses` setting. Ultracite now uses fast-glob, so the old glob override is redundant.
- Replace untyped test globals with Vitest stubs, render form label children explicitly and make regular expressions Unicode-aware. The only route edit in `src/routes/__root.tsx` destructures the existing pathname.
- Run the full Ultracite check in CI after Paraglide compilation. The generated, ignored `project.inlang/.meta.json` lacks a final newline, so exclude that file while retaining checks on project settings.
- Verify with a frozen install, low-threshold audit, translation checks, 11 tests, Ultracite, typecheck and a production build. All 52 local SSR checks passed. The smoke script checks four locales concurrently and limits each to one active request to avoid flooding production.
