# Limelight Dashboard

Single-page Vite + React dashboard for LIVE SSE monitoring and REPLAY of JSONL device streams. Shows uptime/idle/off, energy KPIs, kW and electrical traces, auto insights, CSV export, and gap detection.

## Run locally
1. Install deps  
   `npm install`
2. Start sample SSE server (separate terminal)  
   `node "live_sse_server (1).js"`  
   SSE listens on `http://localhost:8080/stream`.
3. Start frontend dev server  
   `npm run dev`
4. Test REPLAY  
   - `public/device_stream_20min.jsonl` already populated from the provided pack.  
   - Open the app, switch to REPLAY, and press Play.
5. Build preview  
   `npm run build`  
   `npm run preview`

## Usage
- **Mode toggle:** Live connects to `http://localhost:8080/stream`; Replay loads `public/device_stream_20min.jsonl` (or load a file).  
- **Window selector:** 5/15/30-minute sliding window drives KPIs, charts, insights, and CSV.  
- **Gap badge:** Red badge shows if no data arrives for >10s in LIVE mode.  
- **CSV export:** Exports the visible window (or current buffer) to a timestamped CSV.  
- **Permalink:** Copies a URL with mode, window, and last timestamp.  
- **Insights:** Click “Show evidence” to highlight the span on the kW chart.  
- **Replay controls:** Play/Pause, speed (0.25–4x), seek slider, load JSONL.

## KPIs (per one-pager spec)
- Uptime/Idle/Off %: Duration share using consecutive timestamp deltas.  
- Avg kW: Arithmetic mean of `kw`.  
- Energy kWh: `max(kwh_total) - min(kwh_total)` in window.  
- PF Avg: Mean `pf` for RUN + IDLE only (OFF ignored).  
- Throughput units/min: delta `count_total / windowMinutes`.  
- Rolling 60s rate: delta `count_total` in last 60s scaled to per-minute.  
- Phase imbalance %: `(max(ir,iy,ib) - min(...)) / avg(...) * 100`.

## Insights (configurable thresholds)
- **Idle stretch:** Default 30 min per spec; falls back to window length (min 10) to surface insights on the 20-min sample.  
- **Peak 15-min demand:** Highest rolling 15-min average kW.  
- **Low PF:** PF < 0.8 for ≥5 minutes (RUN/IDLE).  
- **Phase imbalance:** Imbalance >15% for ≥2 minutes.

## Validation
- SSE client validates against `schema_v2.json` fields: required enums (state/mode/status), number ranges (pf 0–1, kw/kwh ≥0, count_total integer ≥0), and ISO timestamp.

## Spec snapshot (from the original one-pager)
- Streams: LIVE SSE at `http://localhost:8080/stream` (1 Hz) or 20-minute JSONL replay (1 Hz).  
- Visuals: kW trend with state band, IR/IY/IB and VR/VY/VB mini charts, throughput sparkline.  
- Behaviours: gap badge when >10s without data, CSV export of visible window.  
- Insights menu: idle ≥30 min (with fallback), peak 15-min demand, low PF <0.8 for ≥5 min, phase imbalance >15% for ≥2 min (base-load optional, not implemented).  
- Targets: Lighthouse desktop ≥90, responsive, semantic landmarks, good contrast.  
- Deliverables: live URL, GitHub, ZIP, Lighthouse screenshot (short video optional).

## Lighthouse tips
- System fonts, no external blocking fonts.  
- Recharts + app JS only; minimal blocking assets.  
- Semantic HTML, aria labels on controls, high-contrast light theme.  
- Prefer code-splitting if adding heavy libs; lazy charts if expanded.  
- No images; keep dev server fast for high performance scores.


