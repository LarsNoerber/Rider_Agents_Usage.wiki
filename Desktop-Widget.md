# Windows desktop widget

The desktop widget is a floating Windows window belonging to the standalone app. It is separate from the Windows Widgets board, browser overlay and IDE status bars. For full setup, see [[Windows Desktop|Windows-Desktop]].

## Show and configure

Open Settings > Desktop widget. Appearance controls layout, colors and providers shown in the bar. Behavior & order controls movement, saved ordering and collapse behavior. You can also choose Desktop widget to switch from the dashboard to a compact bar, or enable Show desktop status bar to display it alongside the dashboard.

## Layouts and palettes

| Layout | Presentation |
| --- | --- |
| Classic | Horizontal provider text |
| Compact | Small rounded strip |
| Cards | Provider tiles with quota bars |
| Circles | Circular quota meters |
| Vertical | Providers stacked vertically |
| Mini | Short labels and percentages |

Available palettes are Midnight, Ocean, Forest, Plum and Graphite. Layout and palette save independently. Opacity ranges from 20% to 100%.

## Provider activation versus visibility

Settings > General enables a provider and its background reads. Providers shown in bar chooses which enabled providers appear in the widget. Hiding a segment leaves that provider active in the dashboard. Disable the provider in General to stop its reads.

Move up / Move down controls saved order. Disabled providers retain their place for later activation. Settings changes preserve existing selections on upgrades.

## Interaction

Drag the ridged grip to move the bar. Snap to screen edges applies when a drag finishes; Lock position disables dragging. Click a provider for its plan, bars, update timestamp and reset details. Click it again or outside the popup to close details. Double-click a segment to restore the dashboard. Right-click for refresh, layout, color, pin, dashboard, hide and exit actions.

Optional collapse reduces an idle widget to an AgentMeter handle. Hover expands it. Loading, dragging, open details and menus keep it expanded. Reset countdowns use reported timestamps; freshness labels distinguish stale, unavailable and unknown-age observations.

## Refresh and tray behavior

The widget shares the dashboard's provider snapshots and refresh interval, including while the dashboard is hidden to the tray. During a full refresh it shows Updating providers…, progress and completed-provider count. Segments reveal together when the batch completes, including unavailable or saved-value results.

Closing/minimizing the dashboard hides it to the tray and continues polling. Use Exit to stop timers and provider work. Double-click the tray icon or choose Open dashboard to return.
