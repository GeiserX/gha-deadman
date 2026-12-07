<p align="center">
  <img src="docs/images/banner.svg" alt="gha-deadman" width="900">
</p>

# gha-deadman

[![ci](https://github.com/GeiserX/gha-deadman/actions/workflows/ci.yml/badge.svg)](https://github.com/GeiserX/gha-deadman/actions/workflows/ci.yml)
[![deadman](https://github.com/GeiserX/gha-deadman/actions/workflows/deadman.yml/badge.svg)](https://github.com/GeiserX/gha-deadman/actions/workflows/deadman.yml)
[![License](https://img.shields.io/github/license/GeiserX/gha-deadman)](LICENSE)

A dead-man's switch that runs entirely on free GitHub Actions, with no CLI and nothing to install. It probes a URL on a 10-minute schedule from GitHub's infrastructure, outside your network and your monitoring stack, and messages you on Telegram when the URL stops answering, hourly while it stays down, and once when it recovers. Point it at any URL that is only healthy while your monitoring is healthy, and the watcher is watched, with no infrastructure and no cost.

## Features

- Probes any URL on a 10-minute schedule from GitHub-hosted runners, free on a public repository. GitHub runs it far less often than that, every few hours lately; [How fast it notices](https://geiserx.github.io/gha-deadman/how-it-works/#how-fast-it-notices) has the measurements.
- Two attempts 25 s apart before calling it down, so one network blip does not page you.
- One Telegram message when the URL goes down, a reminder for each hour of outage (sent by the first run after the hour, as GitHub delays scheduled runs), one on recovery with the outage duration.
- Stateless: the workflow's own run history is the state and doubles as the outage log.
- No third-party actions; `curl`, `jq` and `gh` only.
- A weekly keepalive workflow stops GitHub from disabling the schedule after 60 days of inactivity.
- Every threshold is an environment variable in `scripts/check.sh`.

## Quick start

1. Fork or copy this repository (public, so the Actions minutes are free).
2. Create a Telegram bot with [@BotFather](https://t.me/BotFather) and get your chat id.
3. Add the repository secrets `TARGET_URL`, `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` (Settings > Secrets and variables > Actions).
4. Run the `deadman` workflow once by hand, and once with `TARGET_URL` pointed at something dead, to see both paths.

The details of each step are in [Getting started](https://geiserx.github.io/gha-deadman/getting-started/).

## Documentation

Everything below is on the site, https://geiserx.github.io/gha-deadman/.

- [Getting started](https://geiserx.github.io/gha-deadman/getting-started/): the bot, the secrets, and the test that proves the alert fires
- [Usage](https://geiserx.github.io/gha-deadman/usage/): the three Telegram messages and the run history as an outage log
- [Configuration](https://geiserx.github.io/gha-deadman/configuration/): the probe and re-alert thresholds
- [How it works](https://geiserx.github.io/gha-deadman/how-it-works/): the stateless design, the keepalive workflow, and how fast it really notices
- [Troubleshooting](https://geiserx.github.io/gha-deadman/troubleshooting/): the alert that never arrived, a fork that does not run, a late or missing run
- [Development](https://geiserx.github.io/gha-deadman/development/): the tests, the rules for changes, and the docs build

## Support this project

**Disclosure.** The hosting links below are affiliate links: if you sign up through them, the maintainer earns a commission at no extra cost to you.

- [Hostinger VPS](https://www.hostinger.com/vps-hosting?REFERRALCODE=ZETQINFOOMAB): 20% off your first plan with the code `ZETQINFOOMAB`.
- [Railway](https://railway.com?referralCode=QfZlHJ): $20 of credit when you move to a paid plan.
- Every other offer is on the [referrals hub](https://geiserx.github.io/referrals/) and the [support page](https://geiserx.github.io/gha-deadman/support/).

[CashPilot](https://github.com/GeiserX/CashPilot) is a self-hosted dashboard that runs passive-income apps on hardware you already have. What it earns depends on your country, ISP and hardware. Its sign-up links are referral links that also support these projects.

A star on [GitHub](https://github.com/GeiserX/gha-deadman) helps other people find the project. You can also back the work on [GitHub Sponsors](https://github.com/sponsors/geiserx), [Patreon](https://www.patreon.com/geiser) or [Buy Me a Coffee](https://www.buymeacoffee.com/geiser).

## License

[GPL-3.0-or-later](LICENSE)
