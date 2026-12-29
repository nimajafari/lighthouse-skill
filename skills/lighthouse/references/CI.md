# Lighthouse in CI

Gate builds on Lighthouse scores and budgets with [Lighthouse CI (`@lhci/cli`)](https://github.com/GoogleChrome/lighthouse-ci). It runs Lighthouse N times, asserts on the median, and uploads reports.

## Install

```bash
npm install --save-dev --save-exact @lhci/cli@0.18.0
```

> **Bundled Lighthouse version:** each `@lhci/cli` release pins its own Lighthouse
> (and needs Node 22.19+):
>
> | `@lhci/cli` | Runs Lighthouse |
> |-------------|-----------------|
> | **0.18.0** (Dec 2026) | **13.9.0** |
> | 0.17.0 | 13.8.0 |
> | 0.16.x | 13.6 |
> | 0.15.x and older | 12.x (no Insight audits) |
>
> 0.16+ reports include the v13 Insight audits (`*-insight`), its
> `lighthouse:recommended` presets target them, and assertions that use replaced
> legacy audit IDs are mapped to the IDs that replaced them. When you upgrade from
> 0.15.x, re-check every audit-level assertion. Metric, category-score, and
> `resource-summary` assertions carry over unchanged.
>
> **Upgrading 0.16 → 0.17:** audit IDs are unchanged apart from one new informative
> audit (`frame-title-unique`), but Lighthouse 13.7 changed how simulated LCP is
> modeled. Expect LCP and Performance values to move a little. Before you tighten LCP
> thresholds, re-baseline on `main` with the new version. Check `lighthouseVersion`
> in an LHCI report to confirm which version you're asserting against.
>
> **Upgrading 0.17 → 0.18:** Lighthouse 13.9 changed what `link-text`, `unsized-images`,
> `bootup-time` and `legacy-javascript` flag. Re-check any assertion on those.

## Configure — `lighthouserc.js`

```js
module.exports = {
  ci: {
    collect: {
      // Either point at a running server...
      url: ['http://localhost:3000/', 'http://localhost:3000/pricing'],
      numberOfRuns: 3,
      // ...or let LHCI start your server and wait for it:
      // startServerCommand: 'npm run start',
      // startServerReadyPattern: 'ready on',
      // In Docker/CI containers, avoid Chrome crashes from a small /dev/shm:
      // settings: { chromeFlags: '--no-sandbox --disable-dev-shm-usage' },
    },
    assert: {
      preset: 'lighthouse:recommended',
      assertions: {
        'categories:performance': ['error', { minScore: 0.9 }],
        'categories:accessibility': ['error', { minScore: 1 }],
        'categories:seo': ['warn', { minScore: 0.9 }],
        'categories:best-practices': ['warn', { minScore: 0.95 }],
        // Assert specific metrics directly:
        'largest-contentful-paint': ['error', { maxNumericValue: 2500 }],
        'cumulative-layout-shift': ['error', { maxNumericValue: 0.1 }],
        'total-blocking-time': ['warn', { maxNumericValue: 300 }],
      },
    },
    upload: {
      // Quickest: ephemeral public report link in the logs.
      target: 'temporary-public-storage',
      // Or run your own server: target: 'lhci', serverBaseUrl: '...', token: '...'
    },
  },
};
```

Run locally:

```bash
npx --no lhci autorun   # --no: only run the installed @lhci/cli, never download
```

Keep the `--no`: on npm, the name `lhci` is someone else's package, and without `--no`, npx
would download and run that one when `@lhci/cli` isn't installed.

`autorun` = `collect` → `assert` → `upload`. A failed assertion exits non-zero, failing the build.

## Budgets in CI

Lighthouse removed the old LightWallet `budget.json` / `--budget-path` mechanism, so
**budgets in CI are expressed as assertions** (above) rather than a separate budget
file. Use `maxNumericValue` on the metric audits to cap timings/sizes:

```js
assertions: {
  'largest-contentful-paint': ['error', { maxNumericValue: 2500 }],
  'total-blocking-time':      ['error', { maxNumericValue: 300 }],
  'resource-summary:script:size': ['warn', { maxNumericValue: 300000 }],
  'resource-summary:total:size':  ['warn', { maxNumericValue: 1500000 }],
}
```

(`resource-summary:*` byte budgets are in **bytes**; timings in **ms**.)

## GitHub Actions

```yaml
name: Lighthouse CI
on: [pull_request]

jobs:
  lighthouse:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version: 22
      - run: npm ci
      - run: npm run build --if-present
      - name: Run Lighthouse CI
        run: |
          npm install -g @lhci/cli@0.18.0
          lhci autorun
        env:
          LHCI_GITHUB_APP_TOKEN: ${{ secrets.LHCI_GITHUB_APP_TOKEN }}
```

Alternative: the maintained [`treosh/lighthouse-ci-action`](https://github.com/treosh/lighthouse-ci-action) wraps the same flow with less boilerplate and posts results to the PR.

## Tips

- **Pin `@lhci/cli`** (which pins its bundled Lighthouse: 13.9.0 as of 0.18.0) so audit IDs and weights don't shift mid-stream and break assertions. When an LHCI release moves to a new Lighthouse version, re-check every audit-level assertion.
- **Test a built/production bundle**, not the dev server — dev builds are unminified and unrepresentative.
- **Start `warn`, graduate to `error`.** Begin with warnings to learn your real variance, then tighten the ones that matter to `error`.
- **Assert on metrics, not just category scores**, for stable regression gates — `largest-contentful-paint`'s `maxNumericValue` is far less noisy than the rolled-up `categories:performance` score.
