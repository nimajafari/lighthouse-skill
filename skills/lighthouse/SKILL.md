---
name: lighthouse
description: Run Google Lighthouse to measure and verify web quality — performance, accessibility, SEO, best practices, and agentic browsing (AI-agent readiness, WebMCP, llms.txt). Use when asked to "run Lighthouse", "measure performance", "check my Lighthouse score", "audit a URL", "set up performance budgets", "add Lighthouse to CI", or "check if my site works for AI agents".
license: MIT
metadata:
  author: nimajafari
  version: "0.3"
---

# Lighthouse

Run [Google Lighthouse](https://github.com/GoogleChrome/lighthouse) to **measure** web quality and **verify** that fixes actually moved the numbers. Lighthouse audits a URL across Performance, Accessibility, SEO, Best Practices, and (since v13.6) Agentic Browsing and returns a 0–100 score per category plus a list of failing audits with specific guidance.

## When to use this skill

This skill **measures**. Sibling quality skills **fix**. The workflow is a loop:

```
measure (this skill)  →  fix (performance / accessibility / seo / best-practices)  →  re-measure
```

Reach for this skill to: get a baseline score, find the specific failing audits, set a performance budget, gate a build in CI, or prove a change improved (or regressed) a metric. Don't guess at improvements — measure, change one thing, measure again.

## How it works

1. **Pick a target URL** — a deployed URL, or a local dev/preview server (`http://localhost:3000`).
2. **Run Lighthouse** — prefer `scripts/run-lighthouse.sh <url>`; it runs several times, takes the median, and emits compact JSON (full reports are huge and waste context).
3. **Read category scores + failing audits** from the JSON.
4. **Map each failing audit to a fix** using the relevant quality skill.
5. **Re-run** and report the before/after delta.

## Install & run (CLI)

The Lighthouse readme installs it **globally** (v13 needs Node 22.19+), and it drives a
local **Chrome/Chromium** you must have installed:

```bash
npm install -g lighthouse@13.9.1
# or: yarn global add lighthouse@13.9.1

lighthouse https://example.com --view    # basic run; --view opens the HTML report
```

Lighthouse auto-detects an installed Chrome; point it at a specific binary with the
`CHROME_PATH` environment variable.

> **Which Lighthouse is running?** The npm CLI, Lighthouse CI, the Chrome DevTools
> panel, and PageSpeed Insights each ship their own Lighthouse and update on different
> schedules. Upstream expects the 13.7/13.8 releases to reach DevTools in Chrome 161,
> and PageSpeed Insights a couple of weeks after each npm release. Before you compare
> scores from two sources, check `lighthouseVersion` in each report (the version
> appears in the HTML report footer).

For a quick one-off without a global install, `npx lighthouse@13.9.1 <url>` also works — the
published CLI bin supports it, though the official docs only cover the global install.

**Machine-readable run for an agent** (JSON to a file, quiet, headless):

```bash
npx lighthouse@13.9.1 https://example.com \
  --quiet \
  --chrome-flags="--headless=new" \
  --only-categories=performance,accessibility,seo,best-practices \
  --output=json --output-path=./lh.json
```

### The wrapper script (recommended)

`scripts/run-lighthouse.sh` wraps the CLI, runs N times, picks the **median** run (Lighthouse's own guidance for reducing variance), and prints compact JSON to stdout: category scores, the failing audits, and any `runWarnings` (for example, a page that redirected or loaded too slowly). Human logs go to stderr.

```bash
# Usage: run-lighthouse.sh <url> [runs] [categories]
skills/lighthouse/scripts/run-lighthouse.sh https://example.com 3
skills/lighthouse/scripts/run-lighthouse.sh http://localhost:3000 5 performance,accessibility

# The script runs a pinned Lighthouse version (13.9.1). To run another one:
LIGHTHOUSE_VERSION=13.8.0 skills/lighthouse/scripts/run-lighthouse.sh https://example.com 3

# Only in a container or as root, where Chrome can't start with its sandbox on:
LIGHTHOUSE_NO_SANDBOX=1 skills/lighthouse/scripts/run-lighthouse.sh https://example.com 3
```

Example output:

```json
{
  "success": true,
  "url": "https://example.com",
  "runs": 3,
  "lighthouseVersion": "13.9.1",
  "scores": { "performance": 78, "accessibility": 95, "seo": 92, "best-practices": 96, "agentic-browsing": 100 },
  "failingAudits": [
    { "id": "largest-contentful-paint", "score": 0.4, "displayValue": "4.2 s" },
    { "id": "unused-javascript", "score": 0.3, "displayValue": "Potential savings of 180 KiB" }
  ],
  "runWarnings": []
}
```

## Key flags

| Flag | Purpose |
|------|---------|
| `--output=json\|html\|csv` | Report format (repeat for multiple) |
| `--output-path=<path>` | Where to write the report |
| `--only-categories=…` | Limit to any of `performance,accessibility,seo,best-practices,agentic-browsing` |
| `--url-file=<path>` | Audit every URL in a newline-delimited file in one run (add `--fail-fast` to stop on the first failure) |
| `--preset=perf\|experimental\|desktop` | Built-in config; `desktop` switches to desktop form-factor + throttling (default is **mobile**: emulated mid-tier phone + slow 4G) |
| `--chrome-flags="--headless=new"` | Run headless (CI/servers). In Docker/CI containers add `--no-sandbox --disable-dev-shm-usage` (nowhere else: `--no-sandbox` turns off the protection between a page and your machine); since v13.7 the CLI warns when `/dev/shm` is small and that flag is missing, because Chrome can otherwise crash or hang with `PROTOCOL_TIMEOUT` |
| `--throttling-method=simulate\|devtools\|provided` | How to throttle (`simulate` is default lab throttling; `provided` = no throttling) |
| `--extra-headers '{"Cookie":"…"}'` | Send headers/cookies (auth, feature flags). Since v13.8 the values are written as `[REDACTED]` in the report's `configSettings`; older versions write them in plain text, so don't share those reports |
| `--blocked-url-patterns="…"` | Block requests (e.g. measure a page minus third parties) |
| `--save-assets` | Also write the trace + screenshots to disk (debugging) |
| `--quiet` | Suppress progress logging |
| `--view` | Open the HTML report when done |

For every flag (throttling, emulation, `-G`/`-A` gather/audit mode, plugins, etc.), see the complete [references/CLI-FLAGS.md](references/CLI-FLAGS.md) — or run `lighthouse --help`.

## Reading the JSON

Scores are `0–1` floats under `categories`; audit details are under `audits`.

```bash
# Category scores (0–1) → multiply by 100 for the familiar score
jq '.categories | to_entries | map({(.key): (.value.score)}) | add' lh.json

# Core Web Vitals lab values
jq '.audits | {
  LCP: .["largest-contentful-paint"].displayValue,
  CLS: .["cumulative-layout-shift"].displayValue,
  TBT: .["total-blocking-time"].displayValue
}' lh.json

# Failing/opportunity audits worth acting on
jq '[.audits[] | select(.score != null and .score < 0.9)
     | {id, score, displayValue}]' lh.json
```

## Performance budgets

> **Heads up:** the old LightWallet `--budget-path` CLI flag and the
> `performance-budget` / `timing-budget` audits have been **removed** from
> Lighthouse. There is no longer a built-in budget flag on the `lighthouse` CLI.

Enforce budgets in one of two ways instead:

1. **Lighthouse CI assertions (recommended)** — gate a build on metric thresholds
   and category scores with `@lhci/cli`. This is the supported, modern path; see
   [references/CI.md](references/CI.md) for `lighthouserc.js` assertions like:

   ```js
   assertions: {
     'largest-contentful-paint': ['error', { maxNumericValue: 2500 }],
     'cumulative-layout-shift':  ['error', { maxNumericValue: 0.1 }],
     'total-blocking-time':      ['warn',  { maxNumericValue: 300 }],
     'categories:performance':   ['error', { minScore: 0.9 }],
   }
   ```

2. **Assert on the JSON yourself** — for a quick local/CI gate without LHCI, read
   the numeric values out of the report and fail your script:

   ```bash
   lcp=$(jq '.audits["largest-contentful-paint"].numericValue' lh.json)
   awk "BEGIN{exit !($lcp <= 2500)}" || { echo "LCP over budget: ${lcp}ms"; exit 1; }
   ```

## Lab vs. field — read this before trusting a number

Lighthouse is a **lab** tool: one synthetic load, on emulated hardware, with simulated throttling. It is reproducible and great for catching regressions, but it is **not** what real users experience.

- **Variance is real.** A single run can swing ±5–10 points. Run **at least 3 times and take the median** (the wrapper script does this).
- **For real-user data**, use **field** sources instead: [CrUX](https://developer.chrome.com/docs/crux), PageSpeed Insights (which shows both lab + field), Search Console's Core Web Vitals report, or the [`web-vitals`](https://github.com/GoogleChrome/web-vitals) library reporting to your analytics.
- **INP can't be measured in a single Lighthouse load** — it needs real interactions. Lighthouse reports Total Blocking Time (TBT) as its lab proxy; treat field INP as the source of truth.

## Lighthouse v13 note (Insight Audits)

Since v13 (Oct 2025+), Lighthouse [migrated Performance to **Insight Audits**](https://developer.chrome.com/blog/moving-lighthouse-to-insights). Several legacy per-opportunity audit IDs were merged or removed (e.g. CLS-related audits → `cls-culprits-insight`, image audits → `image-delivery-insight`). The *advice* is unchanged; only audit IDs and report grouping moved. When parsing older reports, treat them as a superset, not a contradiction. Pin a Lighthouse version in CI so audit IDs you assert on stay stable.

> **Lighthouse CI bundles its own Lighthouse.** `@lhci/cli` **0.18.0** runs
> **Lighthouse 13.9.0**; 0.17.0 runs 13.8.0. Both report v13 `*-insight` audits. Older
> 0.15.x releases run **Lighthouse 12.x** and report v12 audit IDs. Write LHCI
> assertions against the version LHCI actually runs (check `lighthouseVersion` in its
> reports). See [references/CI.md](references/CI.md).

## What changed in 13.7 and 13.8

The CLI flags, Performance weights, and category membership did **not** change
between 13.6 and 13.8. What changed:

- **Simulated LCP can shift (13.7).** Lantern, the simulator behind the default
  `--throttling-method=simulate`, now models image LCP along its critical request
  path, and the LCP breakdown uses Lantern timings. LCP values and Performance scores
  can move with no change to the site. When you upgrade, re-baseline before you
  compare against older runs or tighten LCP thresholds.
- **New audit `frame-title-unique` (13.8)**, in Accessibility. It flags frames that
  share a title but may have different purposes. It is informative (weight 0, for
  manual review), so it doesn't change the score.
- **Header values are redacted (13.8).** `--extra-headers` / `extraHeaders` values
  appear as `[REDACTED]` in `lhr.configSettings`.
- **`/dev/shm` warning (13.7).** See `--chrome-flags` above.
- **Agentic and SEO fixes.** `llms-txt` now fails when `/llms.txt` returns an HTML
  page (for example a single-page-app fallback or a bot-protection challenge). `robots-txt` accepts the `agentmap`
  (13.7) and `schemamap` (13.8) directives. WebMCP audits run in user-flow snapshots
  (see below).
- **Faster runs (13.8).** Lighthouse now runs only the axe rules that the configured
  audits need, and it waits less for page idle and fetches source maps only once.

## Agentic Browsing category (v13.6+)

Lighthouse 13.6 added an **`agentic-browsing`** category: checks that AI agents can
read and operate the page. Upstream flags it as *still under development and subject
to change*, so treat its audit IDs as unstable and don't hard-gate CI on it yet.

| Audit ID | Checks |
|----------|--------|
| `agent-accessibility-tree` | The accessibility tree is well-formed (agents read the page through it) |
| `llms-txt` | `/llms.txt` follows the recommended format |
| `ard-schema` | The Agentic Resource Discovery (ARD) manifest is valid |
| `webmcp-registered-tools` | Lists the [WebMCP](https://developer.chrome.com/docs/ai/webmcp) tools the page registers |
| `webmcp-form-coverage` | Forms that could be exposed to agents via WebMCP annotations |
| `webmcp-schema-validity` | Registered WebMCP tool schemas are valid |
| `cumulative-layout-shift` | Layout stability (shared with Performance — shifting UI breaks agent clicks) |

**In user flows (13.8+),** `webmcp-registered-tools` and `webmcp-form-coverage` also
run in `flow.snapshot()`. Use this for tools that register only after an interaction,
such as opening a dialog or logging in. `webmcp-schema-validity` still runs only during
a navigation. See [references/PROGRAMMATIC-API.md](references/PROGRAMMATIC-API.md).

Most of these are **not applicable** (`score: null`) on a page with no `llms.txt`,
ARD manifest, or WebMCP tools. They are excluded from the score, not failed. The HTML
report shows this category as a fraction of passed audits; in JSON its `score` is
still a 0–1 float. Fix failures in `agent-accessibility-tree` with an accessibility
skill; for the rest, see [the agentic web guide](https://goo.gle/lighthouse-agentic-web).

## How the Performance score is built

The Performance score is a weighted blend of lab metrics. Weights can shift between versions; these are the weights in 13.x, unchanged through 13.8:

| Metric | Weight |
|--------|----------------|
| Total Blocking Time (TBT) | 30% |
| Largest Contentful Paint (LCP) | 25% |
| Cumulative Layout Shift (CLS) | 25% |
| First Contentful Paint (FCP) | 10% |
| Speed Index | 10% |

Because TBT/LCP/CLS dominate, fixing those moves the score most. Use the [Lighthouse Scoring Calculator](https://googlechrome.github.io/lighthouse/scorecalc/) to see exactly how a metric change maps to points.

## CI and the programmatic API

Kept in references to stay focused:

- **Continuous integration** — `@lhci/cli`, `lighthouserc.js` assertions, and a GitHub Actions workflow: [references/CI.md](references/CI.md)
- **Programmatic (Node) API** — driving Lighthouse with `chrome-launcher` for custom flows, user flows, and bulk runs: [references/PROGRAMMATIC-API.md](references/PROGRAMMATIC-API.md)

## Mapping audits to fixes

| Lighthouse category | Fix with |
|---------------------|----------|
| Performance / Core Web Vitals | a performance or Core Web Vitals skill |
| Accessibility | an accessibility / WCAG skill |
| SEO | an SEO skill |
| Best Practices | a security / best-practices skill |
| Agentic Browsing | an accessibility skill (for the a11y tree) + the [agentic web guide](https://goo.gle/lighthouse-agentic-web) |

For the fix side of the loop, pair this skill with:

- [addyosmani/web-quality-skills](https://github.com/addyosmani/web-quality-skills): fix skills for performance, Core Web Vitals, accessibility, SEO, and best practices.
- [GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance): curated guides on modern web platform features and browser compatibility. When a fix touches HTML, CSS, or client-side JavaScript, look up the native approach before adding a library or polyfill. Without installing it, run `npx modern-web-guidance@latest search "<topic>"`.

## References

- [Lighthouse repo & Node CLI](https://github.com/GoogleChrome/lighthouse/blob/main/readme.md)
- [Understanding the results](https://github.com/GoogleChrome/lighthouse/blob/main/docs/understanding-results.md)
- [User flows](https://github.com/GoogleChrome/lighthouse/blob/main/docs/user-flows.md)
- [Lighthouse CI (budgets via assertions)](https://github.com/GoogleChrome/lighthouse-ci)
- [Scoring](https://developer.chrome.com/docs/lighthouse/performance/performance-scoring)
- [Full CLI flag reference](references/CLI-FLAGS.md) · [CI setup](references/CI.md) · [Programmatic API](references/PROGRAMMATIC-API.md)
