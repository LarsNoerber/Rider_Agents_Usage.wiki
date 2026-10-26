# Troubleshooting

## Start with these checks

1. Identify the edition and installed version. The source version and latest release can differ.
2. Confirm the provider is enabled in that edition.
3. Check the correct official CLI/plugin/website session; logins are not shared automatically between editions.
4. Confirm the account mode can expose the requested quota.
5. Refresh once and read the notice, plan, observation time and reset category.
6. Compare with that same provider/account's official quota view.

## Symptoms and next steps

| Symptom | Check |
| --- | --- |
| Provider missing in Rider | Enable Visible agents and install/load its supported plugin or ACP package. New installations enable only JetBrains AI. |
| Codex unavailable | Check installed CLI, executable path and official CLI login. Restart the host if its PATH predates CLI installation. |
| JetBrains AI unavailable | Sign in within AI Assistant and confirm its quota service is loaded. Internal API changes can require an AgentMeter update. |
| Copilot works on GitHub.com but not Windows | The Language Server needs its own sign-in/device flow and a quota-capable installation. |
| Copilot unavailable in Visual Studio | Sign in there and open Copilot once; older integrations may expose no quota service. |
| VS Code Copilot asks to sign in | Use the AgentMeter GitHub sign-in action. Internal endpoint compatibility is separate from authentication. |
| Claude API connection but no percentage | API-key mode does not expose Pro/Max subscription allowance. Use an appropriate official subscription login if you have one. |
| Claude subscription unavailable | Renew expired credentials in Claude Code. Keychain-only subscription credentials are a documented limitation. |
| Cursor executable opens the editor | Configure Cursor Agent, not the Cursor editor executable. |
| Gemini app works but CLI quota is missing | App, CLI/Workspace and API sessions/quotas differ. Check CLI login, project ID and organization permissions. |
| Gemini temporarily shows older values | Read the original timestamp/notice. A retained value does not prove a successful current request. |
| OpenRouter says No limit | The key has no spending cap; this is not unlimited account credit. |
| Cline/OpenCode/Kilo connects but no quota | Connection inventory/local costs are separate from remaining account credits and subscription quotas. |
| Junie statistics differ from expectations | Check the selected project directory and the CLI's own session; Rider sign-in may be separate. |
| Windows segment missing but provider works | Enable it under Providers shown in bar; provider activation and widget visibility are independent. |
| Dashboard disappears on close | It is in the system tray. Use Exit to stop it or Open dashboard to restore it. |

## Browser-specific problems

### No bar

Enable a provider and grant website access. Protected `chrome://` / `edge://` pages and extension stores cannot display the overlay. Optional all-site permission is needed to show it on ordinary websites beyond permitted provider sites. Reload existing tabs after an extension update. An empty selection hides the bar.

### Popup works on an unrelated page

This is supported: the popup lets you choose any enabled provider, regardless of the current website. The selected provider still needs website permission and a valid session.

### Signed in but no quota

Provider protection, cookie policy, multiple Claude organizations, changed private APIs or unsupported account plans can prevent readings. Open the provider's Usage page. For multiple Claude chat organizations, select one and keep that tab open. A Free Claude account may not report percentage bars. Missing measurements do not identify the plan or prove sign-out.

### Refresh does not run immediately

Browser polling has a one-minute minimum, and HTTP 429 pauses that provider for 15 minutes. Browser sleep can delay alarms. The browser must remain running. Repeated forced reads do not remove provider limits.

### Old values after switching accounts

Use Clear saved usage, then refresh with the new session. Cached measurements retain their original times and can belong to the previous account.

## Gemini diagnostic mode on Windows

Run `AgentMeter.exe --diagnose-gemini` for one bounded read without opening the dashboard. It writes `%LOCALAPPDATA%/AgentMeter/gemini-diagnostic.json` containing safe quota metadata, sign-in state, update time and notices or exception types. Exit code 0 means quota was reported; 1 means unavailable. It does not export credentials or raw responses. Review the file before sharing it. This mode performs a real provider read.

## Before reporting

Read [[Known Issues and Limitations|Known-Issues-and-Limitations]], which records historical static findings rather than completed runtime verification. Follow [[Support]] with a reproducible sequence and redacted evidence. Do not delete provider credential stores as a general troubleshooting step.
