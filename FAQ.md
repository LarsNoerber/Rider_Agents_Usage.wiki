# Frequently asked questions

## Do I need an AgentMeter account?

No. Quotas require the corresponding provider account and supported session. Each edition's account prerequisites are separate.

## Does AgentMeter include Codex chat or an AI subscription?

It displays usage. Install/configure the official provider tools separately for model tasks and authentication. AgentMeter does not supply subscriptions or account allowances.

## Can it show every provider in every editor?

No. See [[Provider Compatibility|Provider-Compatibility]]. The Windows app's ten integrations do not imply ten providers in VS Code, Visual Studio or the browser.

## Why is Copilot's bar increasing while Codex's bar decreases?

Copilot shows consumed quota; Codex shows remaining quota. Both colors warn as exhaustion approaches. See [[Understanding Quotas|Understanding-Quotas]].

## Does D mean daily Codex tokens?

No. It is the compact status label for Codex's reported short allowance window, approximately five hours. W is weekly. Neither is a locally counted token total.

## Is an unavailable value the same as 0%?

No. Zero is a measured value; unavailable means no supported measurement was obtained. An account may be connected without exposing a quota.

## Why are my settings different in the browser and Windows app?

They are separate applications with their own choices, sessions and caches. Neither automatically imports the other's settings.

## Can I use the Windows app without an IDE?

Yes. The self-contained executable runs independently. Supported official agents or sessions are still needed for their provider reads. JetBrains AI Assistant quota remains IDE-specific; Junie CLI is a separate Windows provider.

## Why does Windows keep running after I close the window?

Closing/minimizing hides it to the tray. Selected providers keep polling. Use Exit in the dashboard, tray or widget menu to stop the app.

## Can the browser bar appear everywhere?

On ordinary websites after you grant optional HTTP/HTTPS access. Browser-internal pages and protected sites block overlays. The bar is part of a website, not a native browser toolbar strip.

## Can I hide a Windows widget provider without stopping its reads?

Yes. Change Providers shown in bar. Disable it in General to stop reads. Browser selection controls display and reads together.

## Are OpenRouter spending and OpenCode costs the same thing?

No. OpenRouter reports the connected key's budget/spend across its clients. OpenCode reports local recorded statistics with its own scope.

## Does Remove saved key sign me out of OpenCode too?

No. It removes AgentMeter's OpenRouter vault entry and session copy. An existing official OpenCode OpenRouter connection can remain a fallback.

## Why is source at 1.2.2 while my package is 1.2.1?

Published source and binary releases have separate publication times. Use [[Installation and Downloads|Installation-and-Downloads]] to identify what is available. A source version bump does not itself publish a Store update.

## Does a successful build prove the quota integration works?

No. It establishes compilation or packaging within the command's scope. Live authentication, account compatibility, UI behavior and Store certification need separate evidence.
