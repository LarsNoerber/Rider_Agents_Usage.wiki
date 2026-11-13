# AgentMeter for Rider and JetBrains IDEs

<p><img src="https://raw.githubusercontent.com/LarsNoerber/Rider_Agents_Usage/main/docs/images/agents-usage-logo.png?v=1.2.13" alt="AgentMeter logo" width="160"/></p>

> JetBrains package and shared source version: **1.2.6**. [Download the plugin ZIP](https://github.com/LarsNoerber/Rider_Agents_Usage/releases/download/v1.2.6/agentmeter-1.2.6.zip). Other editor and desktop/browser packages remain at **1.2.4**.

This edition shows provider quotas in IDE status widgets and the AgentMeter Tool Window. Supported providers: Codex, JetBrains AI, Copilot, Claude, Cursor and the optional Gemini integration from Android Studio. For other applications, start with [[Getting Started|Getting-Started]].

## Features

- Separate status indicators for remaining 5-hour and weekly usage.
- Additional JetBrains AI status indicator with the remaining credit percentage when AI Assistant is installed and
  enabled.
- JetBrains AI subscription and top-up credit details in the Tool Window.
- Independent GitHub Copilot status indicator and quota details through its IDE plugin or installed ACP agent.
- Subscription plan displayed in every provider view, with Unknown when the provider has not reported its plan.
- Compact colored bars showing remaining OpenAI/JetBrains AI balances and consumed Copilot quota.
- Compact agent cards with identity accents, subscription badges, and four visible quota/reset/report facts.
- Click an agent's subscription badge to show category balances, full reset dates, refresh interval and availability
  status. Click again to hide the details.
- Agent checkboxes control visibility in both the overview and status bar; deselected quota reads pause.
- Tool Window with quota, reset time, countdown, and progress details.
- Collapsible weekly quest recap with a provider party, quota forecast, and boss battle; it adapts to the Tool Window
  width and remembers its open or closed state.
- Manual refresh and configurable automatic refresh intervals.
- Automatic discovery of `codex` from the system `PATH`.
- English interface, tooltips, settings, and error messages.
- Click the subscription badge for a usage chart with distinct colored series,
  consumed percentages, reset countdowns and rings, and selectable 1/6/24-hour views.
  The local 24-hour history records observations in background provider services; it cannot reconstruct past
  account usage. Observation gaps and quota resets are kept separate.
- Use the **Weekly** and **Games** checkboxes in configuration to activate or deactivate those areas. Both are off
  by default on a fresh installation. Choices survive
  restarts; collapsing a section remains a separate choice.
- Weekly bosses lose 4 HP per observed percentage point of quota consumption. All selected quota providers contribute;
  a 1-point change produces a visible hit. Claude and Cursor participate when quota percentages are available.
- Boss hits flash and briefly shake the boss, with colored feedback such as **Hit by Claude · 4 Points**. Only actual
  quota changes generate hits; repeated refreshes and restored history do not replay attacks.

### Cursor and Claude data sources (JetBrains)

Cursor prefers its official Agent login store: `%APPDATA%/Cursor/auth.json` on Windows, `~/.cursor/auth.json` on macOS,
and `$XDG_CONFIG_HOME/cursor/auth.json` or `~/.config/cursor/auth.json` on Linux. It requests Cursor's usage summary and
can
fall back to Cursor's authenticated current-period endpoint when the web dashboard returns HTTP 403. Shared team
pools are labeled explicitly. Missing finite limits stay unavailable. Automatic account refreshes run at least 60
seconds apart.

Claude reads Claude Code's `.credentials.json` under `~/.claude` (or absolute `CLAUDE_CONFIG_DIR`) and requests the
subscription usage endpoint. Session, weekly, Sonnet and Opus windows appear when reported. The local token scanner
continues to show this month's Claude Code logs. Automatic quota refreshes run at least 180 seconds apart. Expired
credentials require renewal in Claude Code. With an ACP API-key login, the official CLI reports the connection state;
Pro/Max quota percentages do not apply. The selected, installed Claude agent remains visible. Missing local token
records are shown as unavailable rather than zero usage. Keychain-only subscription credentials cannot currently be
read.

These account endpoints and local formats can change. Credentials stay in memory for provider requests, are never
printed or copied into plugin settings/history, and are not sent to other services. Redirects are disabled. No
provider login or token refresh is performed by this plugin.

## Gemini model quotas

When the Gemini plugin is loaded, AgentMeter reads the matching Consumer (Free or paid), Business or Enterprise quota service without reading credentials. Each reported model has its own remaining percentage and available reset time. The subscription badge uses Gemini's public tier name or its explicit Free classification.

Gemini defaults to enabled in Android Studio when no selection is stored. Under **Visible agents**, keep **All models in status bar (including new models)** or turn that option off and select individual models. Selecting no status models hides the Gemini widget while the overview retains all reported quotas. Provider activation still controls polling.

Gemini controls quota updates. AgentMeter labels successful reads as local state reads and shows measurement age as unknown. The user confirmed operation in Android Studio and Rider; not every account tier was independently checked live.

## Usage preview

![Illustrated usage overview for OpenAI, JetBrains AI, and GitHub Copilot](https://raw.githubusercontent.com/LarsNoerber/Rider_Agents_Usage/main/docs/images/agents-usage-overview.png)

Illustrated preview with example balances. Available quotas depend on your subscription and installed provider plugins.
See [Marketplace media](https://github.com/LarsNoerber/Rider_Agents_Usage/blob/main/docs/MARKETPLACE.md) for the image files and listing instructions.

## Install

### JetBrains IDEs

1. Download the plugin ZIP from [GitHub Releases](https://github.com/larsnoerber/Rider_Agents_Usage/releases/latest).
2. In your IDE, open **Settings > Plugins**, click the gear icon, and choose **Install Plugin from Disk**.
3. Select the ZIP and restart the IDE if prompted.
4. Open **View > Tool Windows > AgentMeter**, or click the `OpenAi` status bar widget.

AgentMeter uses the stable plugin ID `io.github.larsnoerber.agentsusage`.

The current CLI integration requires Windows and an IntelliJ Platform IDE version 2026.1 or later. Codex CLI must
already be installed and signed in locally.

### Visual Studio Code

Download `agents-usage-vscode-<version>.vsix` from GitHub Releases, then run **Extensions: Install from VSIX...** in
VS Code. The extension requires Codex CLI to be installed and signed in. Open the **AgentMeter** Activity Bar view,
or click its status bar item to see the reported 5-hour and weekly quotas.
AgentMeter displays quota only; install
the [OpenAI Codex extension](https://marketplace.visualstudio.com/items?itemName=openai.chatgpt)
separately to use Codex as a coding agent in VS Code.

### Visual Studio Community, Professional and Enterprise

Build or download `agents-usage-visualstudio-<version>.vsix`, close Visual Studio and open the package with
Visual Studio's VSIX Installer. Then choose **View > Other Windows > AgentMeter**.
Use **Settings** in the window to configure Codex/Copilot visibility, status display, CLI path and refresh interval.
Codex reports remaining quota; GitHub Copilot reports consumption through Visual Studio's existing quota service.
Click the AI icon in the Standard toolbar or status bar to open Usage. Older Copilot builds may not expose quotas.
The build includes [Visual Studio Marketplace upload materials](https://github.com/LarsNoerber/Rider_Agents_Usage/blob/main/visualstudio/Marketplace/README.md).
See [Visual Studio setup](https://github.com/LarsNoerber/Rider_Agents_Usage/wiki/Visual-Studio).

## Settings

Usage refreshes every 60 seconds by default. Open **Settings > Tools > AgentMeter** to set the CLI path or a refresh
interval between 10 and 3600 seconds. Leave the path empty to discover Codex CLI automatically from `PATH`.

The Tool Window also provides refresh presets of 30 seconds, 1 minute, and 5 minutes, plus a custom interval.
The toolbar stays visible above the agent cards. The Tool Window configuration and IDE Settings both offer **Visible
agents** checkboxes for OpenAI, JetBrains AI, GitHub Copilot, Claude and Cursor. Uncheck an agent to remove its
overview card and
status widget and pause its background quota reads. Providers require their installed ACP package or loaded IDE plugin.
Applying settings updates visibility and refreshes selected providers. Zero quota remains visible.
Fresh Rider installations enable only JetBrains AI; Weekly and Games are disabled. Saved choices are preserved on
updates.
Configuration identifies missing ACP packages beneath their checkboxes. Install them through Rider's ACP Registry;
the usage configuration has no installation buttons.

The same refresh interval applies to all providers. The plugin reads the running AI Assistant quota service and
requests updates through AI Assistant. Sign in to JetBrains AI Assistant to see your balance. Click either status
indicator to open the Tool Window; **Refresh** updates all available providers. The JetBrains AI widget can be toggled
independently in the status bar context menu.

JetBrains AI integration uses an internal AI Assistant API, including its own quota-to-credit conversion. Future AI
Assistant versions may require an integration update. If the API or balance is unavailable, the widget displays `—` with
an explanation instead of a credit amount.

## Build

Use a JDK 25 installation, such as the JetBrains Runtime bundled with a compatible IDE, and set `JAVA_HOME` to its
directory. The plugin targets IntelliJ IDEA 2026.1.2 and compiles to Java 21 bytecode. Its compatibility range starts
at build 261 and has no upper bound; the build verifies against Rider 2026.2.3.1.

```powershell
.\gradlew.bat buildPlugin
```

The installable ZIP is written to `build/distributions/agentmeter-<version>.zip`.
Project identity and the release version are configured in `gradle.properties`.
Both Gradle wrapper scripts are required for builds; see [Build files](https://github.com/LarsNoerber/Rider_Agents_Usage/wiki/Development#gradle-build-files).

To build the VS Code extension, install Node.js 22 or later and run `npm install` from `vscode/`. Then run
`npm run package` in that directory to create `agents-usage-vscode-<version>.vsix`. After installing these npm
dependencies, `.\gradlew.bat buildAllExtensions` builds the JetBrains and VS Code packages. On Windows it also builds
the Visual Studio package when Visual Studio MSBuild is installed.
See [VS Code development](https://github.com/LarsNoerber/Rider_Agents_Usage/wiki/Development#visual-studio-code-extension).

To launch a development IDE:

```powershell
.\gradlew.bat runIde
```

## CLI integration

The plugin invokes the local Codex CLI app-server and requests `account/rateLimits/read`. It does not depend on an
interactive terminal or browser cookies. Changes to this local protocol in future CLI versions may require a plugin
update.

## Privacy

The plugin invokes the locally installed Codex CLI and reads quota information from the installed JetBrains AI
Assistant and GitHub Copilot plugins. Balance refreshes use those plugins' existing provider connections. The plugin
displays this information inside the IDE and does not upload it to any additional server.

## Maintainer and license

AgentMeter is maintained by **Lars Nörber**. Source code and support are available
at [larsnoerber/Rider_Agents_Usage](https://github.com/larsnoerber/Rider_Agents_Usage).

The source code is licensed under the [MIT License](https://github.com/LarsNoerber/Rider_Agents_Usage/blob/main/LICENSE). Use of the distributed plugin is governed by
the [End-User License Agreement](https://github.com/LarsNoerber/Rider_Agents_Usage/blob/main/EULA.md).

See [CHANGELOG.md](https://github.com/LarsNoerber/Rider_Agents_Usage/wiki/Release-History) for release changes.
