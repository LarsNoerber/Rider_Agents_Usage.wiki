# Privacy and data

AgentMeter has no separate account, central quota server or telemetry service. It still processes provider usage and the sessions necessary to request it. Official provider policies continue to apply. See the edition-specific [[Browser Privacy|Browser-Privacy]] and [[Windows Privacy|Windows-Privacy]] pages for detailed disclosures.

## Credentials and connections

Official CLIs and IDE integrations own their sign-in sessions. Supported readers may briefly read a provider's official local authentication store for a quota request to that provider. Credentials must not enter settings, usage history, logs or diagnostic output, and are not forwarded to other providers. Browser readers use browser-managed sessions and fixed provider destinations.

The explicit exception is an OpenRouter key entered in the Windows app: Connect or Save settings saves it in current-user Windows Credential Manager under `AgentMeter/OpenRouter`. Remove saved key deletes that vault entry and the in-memory copy. Deleting a settings JSON file does not delete this credential. OpenCode's own OpenRouter connection can remain a separate fallback after AgentMeter's saved key is removed.

## Local records

| Edition | Local state |
| --- | --- |
| Windows | `%LOCALAPPDATA%/AgentMeter/windows-settings.json` stores choices and paths; `saved-usage.json` stores constrained numeric readings and original times |
| Windows charts | Numeric observations in memory, cleared when the app exits |
| Browser | Extension-local choices, position, numeric saved measurements and sanitized session state; not cloud-synchronized |
| Rider | Persisted IDE preferences and numeric history; no credentials in AgentMeter settings/history |
| VS Code / Visual Studio | Their own edition-specific settings and provider connections |

Numeric cached readings do not establish authentication. The application may need to process transient account/organization identifiers to route a read; these do not belong in the displayed numeric cache. Local usage readers select usage statistics rather than collecting conversations.

## Browser permissions

Provider host permissions permit selected providers' usage reads. Optional all-site HTTP/HTTPS access also allows the page bar on ordinary websites. Clicking the toolbar icon grants temporary activeTab URL access to identify the current provider; it does not replace quota-read permission. The display bar reads no conversation content on unrelated pages. Protected browser pages refuse overlays.

## Remove data

- In the browser, use Clear saved usage after account changes. Uninstalling removes extension storage; manage website permissions in the browser.
- In Windows, exit the app before manually removing its local settings/cache. Check local records separately for packaged-app reset/uninstall. Remove the OpenRouter vault entry separately through the app or Windows Credential Manager.
- Sign out of official provider agents using their own controls. Removing AgentMeter does not promise to remove the provider's session.

Never include keys, access tokens, cookies, authorization headers, raw credential stores or private conversation content in an issue, screenshot or Wiki edit. For reporting steps, see [[Support]].
