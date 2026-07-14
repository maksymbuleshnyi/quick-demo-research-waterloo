# Bricks world model — live in-browser demo

A 21M-parameter action-conditioned world model trained from scratch on a synthetic
two-step brick-assembly example. The model (ONNX, 83MB) runs **entirely in your
browser** via onnxruntime-web (WebGPU, with WASM fallback) — every frame is
generated live by the model, no server involved.

## Controls

- **Next ▶ / ▶ Play** — feed the recorded assembly action scripts through the
  model, frame by frame (each step = 80 live predictions)
- **drag** = camera orbit actions · **scroll** = zoom actions — works mid-step too:
  your camera intent is folded into the step's actions
- **◀ Previous** — restores a snapshot of the world state
- **⤓ Upload & re-ground** — your image replaces the world state

Action space (9-dim per-frame deltas): part `dx, dy, dz` + part rotation (unused) +
camera `dazim, delev, dradius`. The world state is a tensor held by the page;
buttons and mouse only ever send actions.

Best in Chrome/Edge (WebGPU). First load downloads the 83MB model once.
