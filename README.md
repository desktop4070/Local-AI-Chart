# Local AI Chart

Interactive single-file HTML timeline comparing **90 AI models (06-2018 – 12-2026)** on the 914-model [whatmodel.sh](https://github.com/jakemanger/whatmodel) benchmark.

**Live Chart:** https://desktop4070.github.io/Local-AI-Chart/

[![Local AI Chart preview](screenshot_cropped.png)](https://desktop4070.github.io/Local-AI-Chart/)

## Features
* **Non-linear Timeline Scrubber (06-2018 → 12-2026):** Monthly ticks from `12-2022` through `12-2026`, plus `←` / `→` stepping, `Play` timelapse, and a **Cut Future / Dim Future** toggle to hide or dim models released after the selected date.
* **Hardware & Access Filtering:**
  * Filter by **`All`**, **`Local`**, **`Cloud`**, or **`Free ($0)`** (local open weights + free web tiers).
  * Pick your GPU (**`GTX 1050 (2GB)`** up to **`RTX 3090 (24GB)`**, including **`RTX 5070 Ti (16GB)`**), toggle **`+ 32GB RAM`** for MoE/N-gram offload, and toggle **`Full List`** to keep incompatible models visible in dim red (free cloud models stay un-reddened when **`Free ($0)`** is active).
* **Row Pinning & Scroll Lock:** Click any row to pin it in place as you scrub across dates (defaults to `#1`). Press **`L`** to toggle scroll locking, or **`Esc`** / click again to unpin and fall back to center-of-screen tracking.
* **#1 Model History:** Click the **`Top:`** badge to view every `#1` model across the timeline, filtered to your active GPU/access settings.

## Credits
* Benchmark data & rankings: [`whatmodel.sh`](https://github.com/jakemanger/whatmodel) by jakemanger (914-model snapshot).
* My experiences from reading /r/LocalLlama threads across 2022-2026.
* Single-file HTML generated using **Qwen4-35B-A3B**.

## Notes
* This list includes 90 selected models (out of the 914-model snapshot) rather than every model ever released. It focuses mostly on models that I'm more familiar with.
