# OSS Momentum Radar

**Discover promising open-source projects that keep shipping—even before they trend.**

A lightweight, zero-dependency Python tool from the NabuXAI open-source ecosystem.

## Free core, forever

MIT-licensed. No subscription, paid model, credit card, or third-party service required for the core tool. It uses Python's standard library and GitHub's public API. Anonymous requests have strict rate limits; an *optional* token raises that limit. The included GitHub Actions workflow receives GitHub's built-in short-lived token automatically—no personal token setup required.

## What it measures

- **Discovery coverage:** default searches include MCP servers, Rust automation and web data collection, self-hosted agents and deployment, open-source CRM, agent coordination, self-hosted PaaS, CI/CD reliability, infrastructure automation, and server monitoring.
- **Recent activity:** GitHub repositories with pushes in the past 14 days.
- **Multi-window maintenance momentum:** public commits in the last 24 hours, 7 days, and 30 days, sampled from one 30-day API page per repository.
- **Bounded counts:** 100+ is an explicit lower bound when the GitHub API page is full; it is never presented as an exact count.
- **Burst-resistant ranking:** the 7-day commit contribution has diminishing returns and is capped after 30 commits; raw activity is not proof of sustained maintenance.
- **Real star growth:** 24-hour and 7-day deltas require a baseline within 12 hours of the window boundary; 30-day deltas allow a one-day sampling tolerance. Longer gaps are reported as not yet measurable instead of being mislabeled as shorter-window growth. The 30-day value remains unavailable until enough history accumulates.
- **License metadata:** flags unknown SPDX data for manual review.
- **Release and maintenance signals:** shows the latest published GitHub Release, last push date, and GitHub's combined open-issue/pull-request count. A missing release is distinguished from an API lookup failure.
- GitHub Releases metadata scans up to 10 pages (1,000 releases) so older-created but newly published releases are not missed. If all 10 pages are full, the release is reported as unknown rather than claiming an incomplete result; API limits still apply.
- **Ranked shortlist:** saves a Markdown report and a compact history file.

This is a research aid, not a guarantee that a repository is safe, commercially usable, or growing organically.

## Run locally

Requirements: Python 3.10+ and internet access.

```sh
python3 -m unittest discover -s tests -v
python3 radar.py
cat reports/latest.md
```

Customize topics and sample size:

```sh
python3 radar.py --topic "mcp server" --topic "rust automation" --limit 8 --top 5
```

No personal token is necessary for the default small sample. If you hit GitHub API limits, set your own optional `GITHUB_TOKEN` or reduce `--limit`. The workflow updates every six hours using a free standard runner for public repositories, subject to GitHub's platform policies and limits. Scheduled jobs can be delayed. Pull requests run the unit-test job with read-only repository permissions; report updates run only for scheduled/manual executions on main.

## Contributing

Fixes, tests, scoring improvements, and reports of false positives are welcome. Please open an issue before proposing a major new feature. Keep it dependency-free where practical.

## What it does *not* do

It does not scrape LinkedIn, bypass platform access requirements, automatically publish social posts, or silently install dependencies. GitHub search samples are **not** the official GitHub Trending ranking.

License: [MIT](LICENSE).
