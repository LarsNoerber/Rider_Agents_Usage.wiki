# Installation and downloads

## Available GitHub packages

The latest JetBrains release is [1.2.5](https://github.com/LarsNoerber/Rider_Agents_Usage/releases/tag/v1.2.5), built from source commit `0641231ab7f234910f03fb9ec26489a5e8cac198`.

| File in release 1.2.5 | Intended use |
| --- | --- |
| [`agentmeter-1.2.5.zip`](https://github.com/LarsNoerber/Rider_Agents_Usage/releases/download/v1.2.5/agentmeter-1.2.5.zip) | Rider / JetBrains plugin with optional Gemini model quotas |
| [`SHA256SUMS.txt`](https://github.com/LarsNoerber/Rider_Agents_Usage/releases/download/v1.2.5/SHA256SUMS.txt) | Plugin ZIP checksum |

Version 1.2.5 updates the JetBrains package only. Other editions remain available in [release 1.2.4](https://github.com/LarsNoerber/Rider_Agents_Usage/releases/tag/v1.2.4):

| File in release 1.2.4 | Intended use |
| --- | --- |
| `agentmeter-1.2.4.zip` | Rider / JetBrains plugin |
| `AgentMeter-1.2.4-windows-portable.zip` | Standalone Windows app |
| `AgentMeter-1.2.4-win-x64.msix` | Unsigned Microsoft Store submission package; not a normally signed installer |
| `AgentMeter-1.2.4-chrome.zip` | Chrome manual installation |
| `AgentMeter-1.2.4-chromium.zip` | Edge manual installation |
| `agents-usage-vscode-1.2.4.vsix` | Visual Studio Code |
| `agents-usage-visualstudio-1.2.4.vsix` | Visual Studio 2022/2026 x64 |
| `SHA256SUMS.txt` | Published release checksums |

Marketplace submission bundles and media archives are no longer release assets. Release 1.2.1 has also been cleaned up: its notes and checksums now describe only the remaining installation assets. Download only the installation package for your application.

## Rider / JetBrains

1. Download the plugin ZIP without extracting it.
2. Open Settings > Plugins > gear menu > Install Plugin from Disk.
3. Select the ZIP and restart if prompted.
4. Open View > Tool Windows > AgentMeter.
5. Configure Visible agents and the local Codex CLI as needed.

The documented IDE target starts at IntelliJ Platform 2026.1. The current CLI transport requires Windows. Optional provider plugins are installed separately. See [[Rider and JetBrains|Rider-and-JetBrains]].

## Standalone Windows

Extract the portable ZIP and start `AgentMeter.exe`. Keep its accompanying files together. The self-contained app includes its runtime and does not require an IDE. Configure your selected providers under Settings. Closing the dashboard hides it to the tray; use Exit to stop the application.

The release MSIX is unsigned and intended for Store submission. Direct sideloading requires a matching trusted certificate; use the portable package for the documented direct-download workflow. See [[Windows Desktop|Windows-Desktop]].

## Chrome / Edge

Extract the appropriate browser ZIP. Open `chrome://extensions` or `edge://extensions`, enable Developer mode and choose Load unpacked. Select the extracted directory containing `manifest.json`. Open AgentMeter settings, enable providers and grant website access. Sign in on provider websites and reload existing tabs after an update. See [[Chrome and Edge|Chrome-and-Edge]].

## Visual Studio Code

Run Extensions: Install from VSIX... and select the file containing `vscode` in its name. Open the AgentMeter Activity Bar view, configure Codex CLI and sign in to GitHub for Copilot when prompted. The extension displays quota; coding-agent/chat functionality requires the separate provider extension.

## Visual Studio

Close Visual Studio and open the VSIX whose name contains `visualstudio` with VSIX Installer. Start the IDE and open View > Other Windows > AgentMeter. Settings are available under Tools > Options > AgentMeter > General. Installations at 1.0.14 or earlier require removal of the old extension identity before the newer identity is installed. See [[Visual Studio]].

## Integrity and updates

On Windows, calculate a downloaded file's checksum using `Get-FileHash -Algorithm SHA256 -LiteralPath 'C:\Downloads\filename.zip'` and compare with its matching published checksum entry. This checks file integrity against that list; it does not certify provider functionality.

Update through the same edition's normal installation path. For unpacked browser builds, replace the extracted files and click Reload on the Extensions page. Do not assume a change committed to source has already been packaged or published to a Store.
