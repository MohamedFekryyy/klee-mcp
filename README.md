# Klee MCP — Live Music Visualizer & EBU R128 LUFS Meter (by CPL OF MNGS)

Local **Model Context Protocol (MCP)** server built directly into **[Klee](https://www.cplofmngs.com/klee)** — a native desktop live music visualizer and broadcast-accurate ITU-R BS.1770 / EBU R128 loudness meter for **macOS (Apple silicon)** and **Windows**.

Let Claude Desktop, Cursor, Claude Code, or any MCP client read live music telemetry (BPM, bar position, section, tension, frequency stems, LUFS/true peak) and direct 3-layer GPU visuals, 3D camera orbits, bounded shader glides, multi-media trays, and sandboxed custom GLSL shaders — **100% locally over loopback (`127.0.0.1`), with zero cloud audio.**

> **Website & Download:** [cplofmngs.com/klee](https://www.cplofmngs.com/klee)  
> **Note:** This is the MCP companion guide for **Klee by CPL OF MNGS** (audio visualizer & loudness meter), not the unrelated AI desktop chat apps or LLVM symbolic execution tool.

![Klee ray-traced Gargantua black hole visualizer](assets/gargantua-visuals.jpg)
![Klee ITU-R BS.1770 and EBU R128 loudness meters, spectrum, spectrogram, and stereo goniometer](assets/meters-r128.jpg)

---

## Why Klee MCP?

- **Built into the app (`Klee --mcp`):** No Python runtime, Node sidecar, or cloud bridge required. Klee ships a native Rust stdio MCP server inside its ~6 MB desktop binary.
- **Audio never leaves your machine:** Off by default. When enabled, binds strictly to `127.0.0.1:47320` with a per-install Bearer token. Only numeric telemetry and scene names cross the wire — never audio samples.
- **Speculative downbeat timing:** Agents queue `hold`, `drop`, and `breakdown` branches one phrase ahead (`queue_plans`); Klee executes the matching branch right on the next downbeat so LLM latency never shows on stage or on screen.
- **Sandboxed custom GLSL:** Agents can write and live-compile `vec3 shade(vec2 fc)` shaders (`register_shader`) with static loop/size validation and an automatic runtime frame-time guard.
- **Broadcast-grade metering built in:** ITU-R BS.1770 / EBU R128 Momentary, Short-Term, and Integrated LUFS, LRA, 4x oversampled True Peak (`dBTP`), verified against the EBU reference tone (`-20 dBFS` 997 Hz stereo sine = `-20.0 LUFS` / `-20.0 dBTP`).

---

## Quick Start (1-Click or Manual)

1. Install and open **[Klee](https://www.cplofmngs.com/klee)** (macOS 11+ Apple silicon or Windows 10/11 x64).
2. Open **Controls → Setup** and switch on **Allow agents**.
3. **1-click setup (Direct build):** Click **Claude Desktop** or **Cursor** inside Klee to write the config automatically, or **Claude Code** to copy the CLI command.
4. **Mac App Store build / manual setup:** Click **Copy JSON** inside Klee (which pre-fills your exact binary path and `KLEE_TOKEN`), or paste the snippet below.

### Claude Desktop (`claude_desktop_config.json`) / Cursor (`~/.cursor/mcp.json`)

**macOS:**
```json
{
  "mcpServers": {
    "klee": {
      "command": "/Applications/Klee.app/Contents/MacOS/Klee",
      "args": ["--mcp"],
      "env": {
        "KLEE_TOKEN": "<paste token from Klee -> Controls -> Setup>",
        "KLEE_PORT": "47320"
      }
    }
  }
}
```

**Windows:**
```json
{
  "mcpServers": {
    "klee": {
      "command": "C:\\Users\\<you>\\AppData\\Local\\Klee\\Klee.exe",
      "args": ["--mcp"],
      "env": {
        "KLEE_TOKEN": "<paste token from Klee -> Controls -> Setup>",
        "KLEE_PORT": "47320"
      }
    }
  }
}
```

### Claude Code

```bash
claude mcp add klee \
  -e KLEE_TOKEN="<paste token>" \
  -e KLEE_PORT=47320 \
  -- /Applications/Klee.app/Contents/MacOS/Klee --mcp
```

*(If `KLEE_TOKEN` is omitted on a direct install, `Klee --mcp` automatically reads `agent.token` from Klee's local app data directory.)*

---

## MCP Tools (13 tools)

| Tool | Description |
|---|---|
| `get_guide` | Returns Klee's art-direction doctrine, allowed scene/palette/grade whitelists, 3D camera bounds, media controls, and shader limits. **Call this first.** |
| `get_state` | Live musical & visual state: `bpm`, `bar`, `section` (`steady`/`build`/`drop`/`breakdown`), `tension`, `vibe`, stem levels (`kick`/`snare`/`hat`/`sub`/`vox`), active layer shader states, `env3d` camera, loaded media metadata, `pinned_layers`, and queued plans. |
| `list_shaders` | Inspect all built-in GLSL scenes (`gargantua`, `shepard`, `organ`, `monolith`, `eclipse`, `tesseract`, `horizon`, `caustics`, `aurora`, `warp`, `blob`, `kaleido`, `shells`, `crystals`), custom shaders, active bounds, and uniform contract. |
| `set_shader` | Smoothly glide bounded universal (`speed`, `scale`, `reactivity`, `energy`, `contrast`, `detail`, `warp`, `symmetry`, `hueShift`, `saturation`) and scene-specific shader parameters, palettes, or 3-stop hex colors on layers 1–3. |
| `set_env3d` | Glide the unified 3D camera (`zoom`, `yaw`, `pitch`, `roll`, `persp`, presets `wide`/`tilt`/`macro`, continuous `orbit`) across all GLSL, custom, and Three.js scenes without exposing black frame corners. |
| `list_media` | Inspect the loaded multi-image, multi-video, and live camera tray (IDs, kind, display names, active selection, reactivity mode, cycle interval). Never exposes file paths or binary data. |
| `set_media` | Switch active media items, step next/prev/random, change reactivity mode (`pulse`/`smear`/`slices`), set bar/second auto-cycling (`b4`/`b8`/`b16`/`s5`/`s10`/`s20`), or pin an item to a specific layer. |
| `register_shader` | Compile and register a sandboxed custom GLSL fragment shader defining `vec3 shade(vec2 fc)`. Enforces <= 8 KB, <= 4 constant-bounded `for`-loops (<= 64 iterations), max 8 custom shaders, and a runtime frame-time guard. |
| `remove_shader` | Remove a previously registered custom GLSL shader by name. |
| `queue_plans` | Queue speculative `hold`, `drop`, and `breakdown` visual plans for the next phrase downbeat. |
| `apply_plan` | Apply a visual plan immediately outside the bar-locked schedule. |
| `cue` | Fire an immediate performance cue: `flash`, `punch`, `glitch`, `dim`, `blackout`, `swell`, `solo`, `reveal`, or `camera`. |
| `get_events` | Read Klee's recent activity log (plans received/applied, shader changes, cues fired). |

---

## Example Prompts

- *"Read `get_guide` and `get_state`, then set up a dark, high-contrast 2-layer scene for this track with Gargantua on Layer 1 and slow 3D camera orbit."*
- *"Queue a speculative plan for the next phrase: stay restrained on `hold`, cut to `shells` with a subtle `camera` tilt on `drop`, and pull back to `horizon` on `breakdown`."*
- *"Write and register a custom audio-reactive GLSL shader called `prism_rain` using `uKick`, `uHat`, and `uTT`, then glide it onto Layer 2 at 35% opacity."*
- *"Check `get_state` and tell me the current BPM, detected section, and which layers are pinned."*

---

## Local HTTP API (Optional)

Everything exposed over MCP is also available directly over loopback HTTP (`http://127.0.0.1:47320`) with `Authorization: Bearer <token>`:

- `GET /v1/guide`, `GET /v1/state`, `GET /v1/events`, `GET /v1/shaders`, `GET /v1/media`
- `POST /v1/plans`, `POST /v1/apply`, `POST /v1/cue`, `POST /v1/shader`, `POST /v1/shaders`, `POST /v1/env3d`, `POST /v1/media`
- `DELETE /v1/shaders`

---

## Security & Privacy

- Loopback-only (`127.0.0.1`), `Host` header checked against DNS rebinding, 256 KB body cap.
- Bearer token stored locally (`agent.token`), rotatable anytime inside Klee.
- Strict schema whitelisting and numeric clamping on every incoming plan and shader update.
- Zero telemetry, zero accounts, zero audio uploaded.

---

## Links

- **Product & Download:** [https://www.cplofmngs.com/klee](https://www.cplofmngs.com/klee)
- **Help & Audio Routing (BlackHole / Ableton Live):** [https://www.cplofmngs.com/help](https://www.cplofmngs.com/help)
- **Privacy Policy:** [https://www.cplofmngs.com/privacy](https://www.cplofmngs.com/privacy)
- **Made by:** [CPL OF MNGS](https://www.cplofmngs.com)
