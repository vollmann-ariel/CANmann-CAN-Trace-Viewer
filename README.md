# CANmann — CAN Trace Viewer

A desktop/browser tool for inspecting CAN bus logs: decodes every message using **DBC** files and lets you explore the trace and plot signals over time.

It's a single self-contained HTML file (`can_viewer.html`) — no install, no build step, no external dependencies. Open it straight in the browser and everything runs locally: no loaded file (DBC, CSV, ASC) ever leaves your machine.

![CANmann — Plots tab, showing decoded engine signals over time](screenshot.png)

## Usage

1. Open `can_viewer.html` in Chrome/Edge (needs `<input type="file">`, drag & drop, Canvas 2D) — or try it straight from the browser, no download needed, at [vollmann-ariel.github.io/CANmann-CAN-Trace-Viewer/can_viewer.html](https://vollmann-ariel.github.io/CANmann-CAN-Trace-Viewer/can_viewer.html).
2. **DBC files**: load one or more `.dbc` files. Every file you load is remembered across sessions (IndexedDB), so it stays listed — and available in the bus dropdowns below, with your last assignment pre-selected — even after closing and reopening the app.
3. **CAN log**: load a `.csv` (format `Timestamp,CAN_ID,DLC,Data`, the one `CANmann.py` produces) or an `.asc` (Vector ASCII).
4. Assign one DBC per bus under **Bus → DBC Assignment** — only an assigned DBC is used to decode that bus's messages. Save a recurring CAN1/2/3 combination as a named preset (the **+ Preset** button) to reapply it in one click later — saved separately from the Plots signal presets, and persists across sessions too.

## Trace tab

- Virtualized table (handles hundreds of thousands of messages without lag), with filtering by ID/name/channel — `*` works as a wildcard, Escape clears it — and mutually-exclusive "decoded only"/"undecoded only" toggles.
- Decoded signal panel when a message is selected: physical value, raw value, unit, `VAL_` table labels, multiplexing (including extended/cascaded multiplexors, `SG_MUL_VAL_`), DBC comments, and a warning when a message still exceeds the 8 bytes of a single captured frame. Multi-frame messages are reassembled automatically before decoding — NMEA2000 "Fast Packet" (e.g. GNSS position PGNs) and classic J1939 Transport Protocol (BAM and RTS/CTS) — so their real signals decode correctly; select the frame that completes the sequence to see them. Right-click a signal to add/remove it from the Plots area, or to copy its name (or its message's).
- Keyboard navigation: ↑/↓ selects the previous/next message, Page Up/Down jumps by a screenful, Home/End jump to the first/last message. Right-click any row for "Filter by message id" or "Jump to time in Plots" (centers the Plots view on that instant and drops a marker there until you click a chart).
- Undecoded messages show their raw bytes colored green/red where a byte rose/fell versus the previous message with the same id, SavvyCAN-style.
- "Messages Seen" list sorted by frequency, with a green/red indicator for decoded vs. unknown, each message's channel and source, and search by any of those (name, ID, or source — `*` works as a wildcard, Escape clears it). Right-click a message or signal name to copy it.
- "Most Active": ranks signals by how many times their value actually changed — not just how often the message was transmitted — showing each signal's channel and source too, with its own search box (same wildcard/Escape behavior). In Plots, clicking a row adds/removes it from the chart, and right-click also offers "Explore message" (jump to it in "Messages Seen"). In Trace, clicking a row filters to that signal's message instead — the same as clicking it in "Messages Seen" — and right-click offers "Insert in plot area" in place of "Explore message". Either tab's menu can also filter the list down to just that message's signals, or copy its message/signal name.

## Plots tab

- Pick any DBC-recognized signal (from the message list, the "Most Active" panel, or the search box — each showing its message, channel, and source; the search box also takes `*` as a wildcard, Escape clears/closes it, and ranks/counts results the same way as "Most Active", busiest signals first) and it's added as its own stacked lane labeled with its message and source, with its own Y axis.
- Step line (a CAN signal holds its value until the next message).
- Synchronized cursor across every lane, with a readout panel showing each signal's value (with its unit and DBC description) and the real timestamp of its last message — the readout stays compact (switching to scientific notation for very small magnitudes rather than showing a misleading "0"), while each lane's own header mirrors that same value at full precision. Drag a readout row to reorder its lane, or click it to jump straight there.
- Mouse-wheel zoom and free 2D drag — pan the time window and scroll through lanes that don't fit on screen in the same drag, no single-axis lock.
- Alternative table view for each signal, with values shown at full precision.
- Measure the time between two points: click the ruler button to open a live readout next to it — it prompts you to place the first point, ticks in real time as you hover afterward, and freezes once you click the second point. Once both points are placed, every numeric lane header also shows the value change between them instead of its instantaneous value.
- Set a trigger on a lane (a numeric threshold, or a specific `VAL_` label for enum-like signals) and step through every occurrence where the signal enters that condition — the view pans there (animating the move when the target is off-screen) and stays pinned until you click a chart again.
- Right-click the chart area for "Jump to time in Trace" (switches tabs and selects the first message at or after that instant, across any id) or "Save screenshot (PNG)" — exports every added lane, including any scrolled out of view, as a single image cropped to the currently zoomed time range.
- Save the currently plotted signals as a named preset (and which DBC is assigned to each bus), then load or delete saved presets later from the toolbar — persists across sessions, so a recurring set of signals doesn't need to be re-added by hand every time.

## DBC Edit tab

- Create a DBC from scratch or open an existing one to edit — independent of the DBC files loaded for decoding in the other tabs.
- Add/edit/delete messages, signals, nodes (`BU_`), and value tables (`VAL_TABLE_`), including start bit, length, byte order, signed/unsigned, factor/offset, min/max, unit, multiplexing, and receivers.
- Per-signal value tables (`VAL_`) with raw-value range validation tied to the signal's own bit width.
- Search messages and signals by name, ID, or signal (`*` works as a wildcard, Escape clears it).
- Vector/J1939 attributes (`BA_`/`BA_DEF_`) on messages, signals, and nodes, with hover hints for common J1939 attribute names.
- Save writes a `.dbc` file (Windows-1252 encoded) via the native file picker where supported, or a download otherwise.
- Check "Read-only" before opening a file to browse it without risking any edit — every field is disabled and Save is hidden. This preference persists across files.
- "Close" discards the open file and returns to the empty state (asks for confirmation if there are unsaved changes).
- Experimental — keep a backup of any `.dbc` file before editing and saving it.

## Interface

- Once a log is loaded, the header shows its filename alongside live stats — message count, duration, unique IDs, and % decoded.
- Light/dark theme follows the OS preference automatically.
- The left and right panels float as translucent, blurred overlays above the trace/chart area instead of squeezing it — collapse either one from the header buttons, or from the small edge handle that stays visible (with a direction-flipping arrow) even while it's collapsed. In Trace, the search bar and message table shift to stay fully visible in the gap between whichever panels are open; in Plots, the charts always stay full width, visible (blurred) underneath the panels. The toolbar itself (search/filter row) can also be hidden independently to save vertical space.
- Every filter/search field (Trace, Messages Seen, Most Active, Plots, DBC Edit) selects its existing text when focused, so typing replaces it directly instead of requiring it to be cleared first.

## Supported file formats

| File | Format |
|---|---|
| DBC | Windows-1252, standard syntax (`BO_`, `SG_`, `VAL_`, `CM_`), including extended/cascaded multiplexing (`SG_MUL_VAL_`) and floating-point signals (`SIG_VALTYPE_`) |
| Log | `.csv` (`Timestamp,CAN_ID,DLC,Data`) or `.asc` (Vector ASCII, multi-channel) |
| Log | `.txt` from DG Diagnostics (DG Technologies / DPA adapters, J1939) — detected by its content, not its extension. Messages the tool already reassembled (BAM/RTS) are matched to the DBC by PGN + source address, since the tool doesn't record their real priority |

Bit-level decoding (Intel/Motorola, signed values, multiplexing, multi-frame reassembly — NMEA2000 Fast Packet and J1939 Transport Protocol — and truncation of messages that still exceed a single captured frame) was validated against [`cantools`](https://github.com/cantools/cantools) before the first version shipped, and against real production DBC files since.

The app checks its own GitHub repo on startup and shows a banner if a newer version is available; updating overwrites the local file in place (or downloads it, in browsers without that capability).

## Known limitations

- Doesn't read raw `.blf` binary files — Vector BLF uses compressed containers in a proprietary format. Convert to `.csv` or `.asc` first (for example with `python-can`).
- The DG Diagnostics log format isn't publicly documented; its fields (e.g. `TS` in milliseconds) were inferred from real captures. Each CAN channel there has its own timestamp counter that drifts from the others, so in a multi-channel DG file the order of rows across channels isn't reliable (single-channel files are fine).
- Built for desktop Chrome/Edge; not optimized for mobile.
