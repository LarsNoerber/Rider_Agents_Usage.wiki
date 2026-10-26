# Support and contributing documentation

Search existing [GitHub issues](https://github.com/LarsNoerber/Rider_Agents_Usage/issues) before opening a new report. Start with [[Troubleshooting]] and the guide for your edition.

## Useful issue details

```text
Edition: Rider / Windows / Chrome or Edge / VS Code / Visual Studio
Installed AgentMeter version:
Operating system and version:
IDE or browser version:
Affected provider and official integration/CLI version:
Account mode or tier (no account identifier):
Steps to reproduce:
Expected result:
Actual result and safe on-screen notice:
Observation time / whether the value is saved or stale:
```

Describe one reproducible problem at a time. For refresh issues, state whether the provider was enabled, whether you changed accounts/settings during a read, and whether the official provider view showed a quota. For layout problems, include screen scaling, widget style and a redacted screenshot if helpful.

Do not attach keys, tokens, cookies, raw HTTP responses, authorization headers, credential files or private conversation content. Redact personal account names and identifiers. Screenshots with illustrative balances should be labelled as examples, not live authentication evidence.

## Requests and contributions

For feature requests, name the edition and describe the user task and expected display. New providers need a supported quota source; local tokens or spend must not be presented as an inferred subscription balance.

For code work, read [[Development]], [[Architecture]] and the repository's AGENTS.md. Keep provider-specific logic in provider folders, preserve stable IDs/settings, and avoid reading providers on the UI thread. Build only the requested edition and run tests only when requested under the project rules.

For documentation corrections, name the Wiki page, installed version and the inaccurate statement. These pages are based on published source documentation. Check version differences before changing instructions to match an older package.

## Wiki provenance

Initial Wiki preparation date: October 26, 2026. Source version: 1.2.2. Source revision: [`00dd87e19ef7`](https://github.com/LarsNoerber/Rider_Agents_Usage/commit/00dd87e19ef73186b5c7c9e77b1f050994740dcc). Latest published GitHub release observed: v1.2.1. The Wiki publication adds documentation only; it does not build, release, install or authenticate any edition.
