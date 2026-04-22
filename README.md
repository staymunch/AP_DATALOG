# Accessport Datalog Viewer

A dark, no-nonsense, in-browser viewer for COBB Accessport CSV datalogs. Drop a log, see your run. No servers, no accounts, no upload — everything happens in your browser.

![screenshot](screenshot.png)

## Features

- **Drag-and-drop or browse** a `.csv` datalog exported from COBB Accessport (or paste it directly).
- **Four synced time-series charts** — Boost, AFR, Ignition Timing, Throttle — stacked vertically with a shared x-axis.
- **Hover scrubber** — read exact values across every channel at any moment in the run.
- **Click to pin** the cursor so you can compare values without keeping the mouse still.
- **Anomaly highlighting** — unexpected boost drops and timing-pull events get shaded and listed in an event log.
- **Stat cards** — peak boost, average WOT AFR, max timing pull, peak RPM, WOT time, run duration.
- **Monospace everything** — all numbers render in JetBrains Mono with tabular figures so columns line up.
- **Sample data on load** — charts render immediately with a realistic fake pull so you can try it without a file.

## Quick start

Just open `index.html` in a modern browser (Chrome, Edge, Firefox, Safari). That's it — it's a single self-contained HTML page that loads React and fonts from a CDN.

### Host it on GitHub Pages

1. Create a repo, push this folder.
2. Settings → Pages → Deploy from branch → `main` / `root`.
3. Visit `https://<your-username>.github.io/<repo-name>/`.

### Run locally without internet?

The page loads React, ReactDOM, Babel, and Google Fonts from CDNs. For true offline use, vendor those files and rewrite the `<script>` / `<link>` tags to point at local copies.

## Supported CSV formats

The parser looks for these channel names (case-insensitive substring match) anywhere in the first 20 rows of the file:

| Channel  | Matches any of                                                       |
| -------- | -------------------------------------------------------------------- |
| Time     | `time (sec)`, `time (s)`, `time (ms)`, `time`                        |
| RPM      | `engine speed`, `rpm`                                                |
| Boost    | `boost pressure`, `manifold relative`, `manifold abs`, `boost`       |
| AFR      | `afr`, `air/fuel`, `lambda`, `wideband`                              |
| Timing   | `ignition timing`, `ign timing`, `timing advance`, `timing`          |
| Throttle | `accel pedal pos`, `pedal pos`, `throttle pos`, `throttle`, `tps`    |
| Gear     | `gear`                                                               |

It handles:

- Metadata preamble lines before the real header row (COBB Accessport logs usually have these).
- UTF-8 BOM.
- Quoted CSV fields.
- Time columns in seconds or milliseconds (auto-detected from the header).
- Units embedded inside numeric cells (stripped automatically).

Missing channels are listed in a banner after load; the app still renders whatever it found.

## Anomaly detection

- **Boost drop** — boost falls ≥ 5 psi over a 300 ms window while starting above 8 psi and throttle stays above 50%. Catches gear shifts, wastegate flutter, or boost leaks. Shown as a shaded red band on the Boost chart.
- **Timing pull** — current timing drops ≥ 3° below a rolling 500 ms max baseline while boost is above 5 psi. Catches knock events. Shown as a shaded band on the Timing chart.

Thresholds are hard-coded in `detectAnomalies()` inside `index.html` — tweak them to taste.

## Privacy

Nothing leaves your browser. The page does not `fetch()` or `XHR` anything about your data. CDN requests are only for the React / Babel / fonts bundles.

## Known limitations

- CSV files stored in **OneDrive / Dropbox as "cloud-only" placeholders** may fail to read with a "permission" error. Mark the file for offline availability first, or just drag-drop it onto the drop zone.
- Very long logs (> ~50k samples) will render but the hover scrubber can get choppy — the charts redraw as SVG on every cursor move.
- The event log lists anomalies in detection order; it is not sortable yet.

## Tech

- Single HTML file.
- React 18 + Babel standalone (no build step).
- Pure SVG charts, no chart library.
- Fonts: Inter + JetBrains Mono.

## License

MIT — see [LICENSE](LICENSE).

## Contributing

PRs welcome. Good first issues:

- Add a lambda → AFR toggle for wideband logs in λ units.
- Export pinned-cursor readout as a shareable URL.
- Multi-file overlay (compare two runs).
- Configurable anomaly thresholds via a tweaks panel.

## Not affiliated

This project is an independent tool. COBB Tuning and Accessport are trademarks of their respective owner. This viewer is not endorsed by, affiliated with, or supported by COBB.
