# December 22 dependency review

[PR #67](https://github.com/BallLightningAB/balllightning/pull/67) was the only open PR. Its base already included main at `0876356`. There were no unresolved review threads or open GitHub security alerts.

- The [original CI run](https://github.com/BallLightningAB/balllightning/actions/runs/50751449382) failed because Biome 2.6.11 rejected `nursery.useSortedClasses`. Keep Biome 2.5.14 and Ultracite 7.8.3 together until the lint configuration and preset can migrate together. Accept the other 23 updates.
- A fresh audit found two denial-of-service advisories. The lockfile resolves [parse5](https://github.com/advisories/GHSA-wp8c-jm64-5g84) through jsdom at 8.1.1 and [postcss-selector-parser](https://github.com/advisories/GHSA-67xj-gfww-g738) through Tailwind Typography at 7.2.1. The full low-threshold audit passed without exceptions.
- The frozen install, Paraglide compilation, 393 keys and placeholders in en/sv/de/fr, 11 Vitest tests, formatting, lint, typecheck and production build passed. The built preview passed all 52 routes with conflicting language headers and cookies, including localized metadata, canonical URLs, alternates and internal links.
- Check [PR CI and Vercel](https://github.com/BallLightningAB/balllightning/pull/67/checks) before merging. Verify main CI, Gitleaks SARIF and the [production deployment](https://github.com/BallLightningAB/balllightning/deployments), then repeat localization checks after two minutes.
