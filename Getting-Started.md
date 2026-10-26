# Getting started

## 1. Choose where you want to see usage

Use an IDE edition for quotas alongside your editor, Windows desktop for an independent dashboard and floating widget, or Chrome/Edge for provider website sessions. Applications have separate settings, sessions and caches. Installing one does not configure the others.

## 2. Install the correct package

Follow [[Installation and Downloads|Installation-and-Downloads]]. Visual Studio and VS Code both use VSIX files, but their files are not interchangeable. A JetBrains plugin ZIP is installed directly in the IDE; a browser ZIP is extracted before Load unpacked.

## 3. Establish the provider connection

AgentMeter has no central account. Each provider requires its own supported official session. Codex CLI, a provider website, an IDE plugin and a desktop agent may all have separate authentication. Signing in on GitHub.com alone does not sign in the Copilot Language Server used by the Windows app.

For subscription quota, use a subscription account mode when supported. An API-key connection can work while exposing no subscription percentage. Follow [[Accounts and Authentication|Accounts-and-Authentication]] for your edition.

## 4. Enable only the providers you use

In Rider, new installations enable only JetBrains AI. Use Visible agents to enable other installed integrations. In Windows, enable providers under Settings > General. In the browser, select providers and grant website access. VS Code and Visual Studio expose their provider selections in AgentMeter settings.

Disabled providers stop quota reads. Windows has a separate bar visibility choice: hiding a segment does not disable its provider. In the browser, provider selection controls both reads and display.

## 5. Refresh and interpret the result

Refresh after signing in and compare with the same account's official quota view. Read the plan, unit, reset time and observation time alongside the percentage. OpenAI and JetBrains AI show remaining quota; Copilot and Cursor show consumption. Gemini's direction depends on its integration. A dash means unavailable, not zero. See [[Understanding Quotas|Understanding-Quotas]].

## 6. Customize the display

Open provider details through subscription badges where supported. Windows offers six widget layouts and five palettes. Browser settings control the page bar, permissions, position and warning threshold. Rider offers optional Weekly and Games areas; both start disabled.

If a value is missing, follow [[Troubleshooting]] before changing credentials. A connected account may legitimately have no supported quota.
