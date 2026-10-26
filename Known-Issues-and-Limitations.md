# Known issues and limitations

This page describes documented integration limits, not a claim that all runtime paths have been tested. Consult [open issues](https://github.com/LarsNoerber/Rider_Agents_Usage/issues) and the current edition guide for subsequent reports and fixes.

## Provider compatibility

Several quota sources use internal APIs, private web endpoints, local store formats or optional IDE services. Providers can change them independently of AgentMeter. Authentication can succeed without exposing a supported quota. Missing measurements remain unavailable rather than estimated percentages.

JetBrains AI is available through its IDE integration, not the standalone Windows app. Junie CLI is a separate provider. VS Code and Visual Studio support Codex and Copilot; additional desktop providers are not included there.

## Platform and installation

The documented JetBrains Codex CLI transport requires Windows. The Visual Studio extension targets 2022/2026 x64. Windows portable builds are self-contained; the release MSIX is unsigned and intended for Store submission. An ARM64 build can require manually configured compatible CLI paths because detected ACP packages may target x64.

## Authentication and account modes

Website, CLI and IDE sessions are not interchangeable. Claude API-key mode does not expose Pro/Max subscription quotas; Keychain-only subscription credentials cannot currently be read by the documented file-based path. Gemini CLI/Workspace, Gemini Apps and API quotas are different products. Connection inventories for Cline/Kilo/OpenCode do not remotely validate every stored key.

## Browser behavior

Protected browser pages cannot display the overlay. Website permission and valid provider sessions are required. Multiple Claude chat organizations may need an open tab with the intended organization selected. A Free Claude account can have no supported percentage bars. Dynamic GitHub pages or provider protection may prevent readings even while the website works normally.

The browser must keep running for polling. Sleep can delay alarms, and HTTP 429 imposes a 15-minute provider pause. Live signed-in coverage across every plan and browser remains incomplete. Packaging checks and demo screenshots do not establish authenticated provider functionality.

## Saved data and history

Saved values retain their original observation times and never prove a current connection. Clear browser saved usage after switching accounts. Local charts cover observed snapshots rather than complete billing history. Windows charts start fresh when the process exits; its numeric saved-usage fallback is separate. Review notices and original timestamps when a provider fails.

## Evidence boundaries

A successful build proves compilation or packaging within its scope. It does not prove provider authentication, Store certification, every IDE version or all interactive UI paths. This Wiki publication did not build applications, run tests, sign in or perform live quota checks.

For practical recovery steps, see [[Troubleshooting]]. For reporting, see [[Support]].
