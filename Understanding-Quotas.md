# Understanding quotas

## Remaining and consumed percentages

| Reading | Interpretation | Example |
| --- | --- | --- |
| Codex | Remaining quota | 80% means 80% of the reported window is available |
| JetBrains AI | Remaining credit quota | 20% means little reported allowance remains |
| Claude subscription | Remaining quota | Session and weekly windows may differ |
| Copilot | Consumed quota | 20% means 20% used and 80% available |
| Cursor | Consumed quota | The bar grows as usage increases |
| Gemini CLI / Workspace | Remaining reported quota | Separate model/project allowances may apply |
| Gemini Apps in browser | Consumed web quota | Separate from CLI and API quotas |
| OpenRouter capped key | Remaining key budget | Applies to the connected key's configured budget |

Other Gemini sources can carry different labels: always read the displayed category and direction. Warning colors represent proximity to exhaustion, including when the visible number is consumed quota.

## Status examples

`OpenAi | D=78% - W=42%` reports 78% remaining in the short quota window and 42% in the weekly window. D is the compact label used for Codex's approximately five-hour allowance; do not read it as a calendar-day token budget.

`JetBrainAi | 70%` means 70% remaining. `Copilot | 38%` means 38% consumed. OpenAI D and W have independent quota colors. Percentage text is colored directly, without usage dots.

## Separate windows and categories

A provider can enforce several limits at once: session, weekly, model-specific, premium requests or included credits. Do not add their percentages together. A reset applies only to the window it labels. A countdown reaching zero triggers or anticipates another observation; it does not itself prove the provider reset your quota.

## Quota, tokens, spend and balances

Local token/cost totals record activity on the machine or selected project. They do not establish the remaining subscription allowance. Cline/OpenCode/Kilo statistics and Junie project totals have different scopes and periods; consult the provider details. Missing history is unavailable rather than a guaranteed zero.

OpenRouter's key budget can be shared by several clients using that key. No limit means no spending cap on that key; it does not mean unlimited account credit. Kilo Gateway balance is separate from BYOK connections. Junie CLI statistics and JetBrains AI Assistant credits are distinct sources.

## Fresh, saved and unavailable values

An unavailable value is not zero and does not prove that an account is signed out. A known connection can lack a supported quota. Conversely, a saved number does not establish current authentication.

Saved readings keep their original observation time. They may belong to a previous account. Clear saved browser usage after changing accounts. Windows retains numeric values across restarts, while its chart history starts fresh when the process restarts. Historical provider-specific fallback limitations are documented in [[Known Issues and Limitations|Known-Issues-and-Limitations]].

Charts show observed snapshots, not the provider's complete billing ledger. Gaps, resets, rounding and different observation times can explain differences between AgentMeter and a provider page.
