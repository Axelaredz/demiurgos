# PLAYCANVAS role changelog

## 9.1.0 — 2026-12-06
- Parent updated to PROTOS 15.0.0 (from 14.0.0).
- `stack_baseline.snapshot` date refreshed to 2026-12-06; clarified snapshot is not installed truth and points to `node_modules/playcanvas/build/playcanvas.d.ts` as API oracle when present.
- `webgpu_webgl2` entry expanded with verified browser/OS notes (2026-12-06) from PlayCanvas supported-browsers documentation; added guidance to set `createGraphicsDevice` options deliberately and verify runtime device type.
- `EN3`: clarified AppBase usage, input wiring notes, and full-window resize pattern (`FILLMODE_FILL_WINDOW` / `RESOLUTION_AUTO` / `app.resizeCanvas()`).
- `EN4`: tightened guidance on explicit `deviceTypes` order, `powerPreference`/`displayFormat` deliberation, runtime device logging.
- `EN5`: clarified asset loading via `app.assets`, batching with `AssetListLoader`, waiting for load and explicit error handling.
- `MP2`: added note to verify `@colyseus/*` import paths against installed packages/types (0.18).
- `MP4`: expanded reconnection guidance (0.18) covering `allowReconnection`, `reconnectionToken` storage/refresh, `client.reconnect`, expired-seat rejoin flow.
- Sources consulted (non-exhaustive): PlayCanvas Engine README/context7 library rules, PlayCanvas User Manual supported browsers page (fetched), Colyseus 0.18 docs snippets (Context7). No weakening of POLICY gates; guidance/minor clarifications only.
