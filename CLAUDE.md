# bolometer

A thermal camera on an uncooled microbolometer core, looking at the clip, for Resolume
Arena/Avenue as one FFGL effect. Each pixel is a thermal mass with a 12 ms time constant,
read out at the export-limited 9 Hz (or 30/60 Hz), frozen for 23/26 s by each flat-field
correction, drifting between shutters, with a narcissus spot at the centre; plateau
equalisation and an unsharp mask make the picture, through one of four palettes. Temperature
is the clip's encoded luma × alpha, 15–40 °C. C++/GLSL, CMake MODULE → universal `.bundle`
(macOS). MIT.

| id | display name | bundle | type |
| --- | --- | --- | --- |
| `BO01` | `SW Bolometer` | `Bolometer.bundle`, `com.stoatworks.ffgl.bolometer` | effect |

Read `AGENTS.md` before touching the camera (`Camera::Advance`, `weightsAt`, the FFC
schedule), the clock, the AGC (histogram, LUT, damping), the halo, the narcissus, the drift,
the composite or the resize.

## Commands (CMake)
- Configure: `cmake -B build -DCMAKE_BUILD_TYPE=Release` (the harness is on by default:
  `-DBOLOMETER_BUILD_TOOLS=ON`)
- Fast dev build: add `-DCMAKE_OSX_ARCHITECTURES=arm64`
- Build: `cmake --build build -j8`
- Install to Resolume: `cmake --install build` (into Arena's Extra Effects).
  Never from a shared session on this Mac. Arena 7.29 here has loaded v0.1.1 over its REST
  API (the presets listed, recalled and drawn as stills); nothing more.
- Render offline: `./build/bmtest --out /tmp/b.png` (the defaults over the harness's card,
  360 frames at 60 fps); the summary line gives the sensor frames read out and the FFCs
- A clip of your own: `--clip clip.rgba` (raw RGBA at `--size`, top row first)
- List parameters: `./build/bmtest --list`
- Set anything by name: `./build/bmtest --set "Frame Rate=60 Hz" --set "Drift=0.5"`
  (a standard control takes the host's 0..1; an option takes its name)
- Press something later: `./build/bmtest --out /tmp/b.png --at 100 "Shutter=1"`
- Film: `./build/bmtest --film 600 --size 1280x720 --script cues | ffmpeg -f rawvideo -pix_fmt rgba -s 1280x720 -r 60 -i - out.mp4`
- A clip through it: `ffmpeg -nostdin -i in.mov -vf scale=W:H -f rawvideo -pix_fmt rgba - | ./build/bmtest --pipe --fps 30 --size WxH | ffmpeg -f rawvideo -pix_fmt rgba -s WxH -r 30 -i - out.mp4`
  (the plugin takes its clip premultiplied, as Resolume hands it: add `,premultiply=inplace=1`
  to the filter for a clip with alpha, as verify.sh does)
- `--repeat N` (on `--pipe`, `--film`, `--out`): every frame drawn N times at one SetTime, as
  Resolume draws an instant for preview, output and thumbnails

## Verify
- Everything: `OXBOW=/path/to/oxbow tools/verify.sh` (GLSL reserved words, `glslc`, the
  submodule pin, a fresh universal build with no warnings, lipo, plist, ad-hoc signature,
  `oxbow probe` and `selftest` (required: no oxbow is a failure, exit 1); every check at
  1280x720 and 320x180; every check again on Apple's software renderer at 320x180;
  `--offline`; `--pipe`; the output alpha on Resolume's two clips with alpha (required;
  `ALPHA_CLIPS=folder` overrides `/Applications/Resolume Arena/media/Shop74`; decoded
  premultiplied, and no channel may sit more than a code over its alpha); "Repeat draws" (600
  frames of `--film` at 64x36 once and with `--repeat 3`, `cmp` identical); the negative
  controls; 27 mutants; the sweep; "Arena presets"; the bench). `KEEP_BUILD=1` reuses
  `build-verify/`.
- Every check at once: `./build/bmtest --all` (16 checks). One at a time (`--size WxH`: that
  raster alone):
  - **No GL**: `--camera` (the camera's weights against RK4 of the lag, through an FFC, at
    24/60/144 fps; the readouts at their instants), `--instants` (10 minutes at nine host rates
    and three sensor rates, from 0 and from 4.99e8 ms: every readout and FFC against integer
    arithmetic).
  - **The bolometers and the clock**: `--thermal` (the settled temperature from luma × alpha;
    τ = 12 ms from the state at 24/30/60/144 fps), `--clock` (the frames the picture changes on,
    the readout's instant, a clock at 4.99e8 ms, the unit vote offline), `--shutter` (the
    frozen instants, a press, the bolometers under the shutter).
  - **The picture**: `--agc` (the GPU's histogram against the card's count, plateau
    equalisation's levels, the damping per sensor frame), `--manual`, `--halo` (an edge's
    overshoot sums against the kernel's), `--narcissus` (the profile against a chord sum),
    `--drift` (linear in age, half in the columns, reset with a new pattern, capped),
    `--palette`, `--alpha`.
  - **The host's habits** (v0.1.1): `--diag` (the process's first constructor under 1 ms and,
    outside Resolume, no disk; InitGL makes the log folder through a path with a quote in it). **It must run in a
    process of its own**, before anything else constructs the plugin or opens the log; verify.sh
    and `--all` arrange that. `--redraw` (every frame drawn three times at one SetTime = drawn
    once, byte for byte, host seconds and ms at 4.99e8).
  - **The rest**: `--resize` (mid-run: the state, the held frame and the AGC carry over),
    `--glstate` (three frames, DeInitGL, InitGL and a frame more under a dirtied host: viewport,
    blend, clear colour, VAO, array buffer, renderbuffer, program, draw/read framebuffers,
    textures on units 0-3, active unit, pack/unpack alignment, all put back).
  - An option must not share a name with a check flag (hence `--repeat` the option and
    `--redraw` the check).
- The checks can fail: `./build/bmtest --negative` (40 wrong models; three on `--redraw`),
  `tools/mutate.sh` (27 mutants, arm64, 320x180, perl alarm at 300 s; `ONLY=n` runs one,
  `DRY=1` only checks every target is there once). A mutate.sh target or mutant cannot
  contain `|`: the fields are split on it.
- No dead controls: `python3 tools/sweep.py` (`--bare` drops the per-control contexts: 3
  dead by design, AGENTS.md says which).
- Render cost: `./build/bmtest --bench` (720p, 1080p and 2160p; the defaults, 60 Hz with
  Halo 0 and 60 Hz with Halo 3; GPU time and the whole frame). Known, not fixed: the halo's
  blur is about 6.8 ms of GPU per readout frame at 2160p on the M4 Max (9.08 ms with, 2.30
  without).
- `BMTEST_RENDERER=software` runs any of it on Apple's software renderer.
- Shared Mac: arm64 builds while iterating, no 4K loops, never kill a process you didn't start.

## Arena presets
- SW Bolometer (`presets/arena/Video Effects/SW Bolometer/`) has six, all Arena-only (there is
  no Preset control): Export Ironbow, Crisp White Hot, Black Hot Patrol, Tired Core, Lab
  Rainbow (Manual), Hard Halo. Ledger `BO01` (`arena_presets_embed(bolometer_core … BO01)`).
- **`presets/arena.json` is hand-written**, values in the host's 0..1. Edit it, then
  `python3 ~/Projects/infrastructure/stoatworks-backend/resolume-presets/arena_presets.py build <worktree>`
  for `presets/arena/**.xml`, compiled in by `cmake/ArenaPresets.cmake`. Commit both: the
  build only embeds the XML. Choices are by option NAME, looked up in
  `presets/arena-schema.json`. verify.sh's "Arena presets" step runs `build . --check`
  (`ARENA_PRESETS_KIT` overrides the kit's path; skipped loudly without it).
- `keep`: Mix, Opacity. Shutter is an event, so no preset can press it. The About block is
  never carried.
- `presets/arena-schema.json` is `arena_presets.py harvest <worktree>` against a running
  Arena; redo it when a control changes. `check` and `shots` need Arena restarted on the new
  build.
- `source/ArenaPresets.{h,cpp}` and `cmake/ArenaPresets.cmake` are vendored by the kit's
  `sync.sh`; edit the master. The constructor calls `installBundled`, which writes only inside
  Arena/Avenue, once per process, and never deletes: keep preset names stable once shipped.

## Notes
- **All time is on the CPU in double** (`Camera`): the sensor instants k/f from an epoch, the
  FFC schedule, the drift's age. The shaders see only weights, d^m, the drift's amplitude and
  seed, and flags. Nothing counts host frames.
- A frame with a new sensor instant runs readout → state → histogram → LUT → display → blur ×2
  → shown → composite; a frame without one runs state → composite and shows the held frame.
- The histogram is GL_POINTS from a fixed 256 × 144 grid, additive into 512 × 1 R32F: the same
  36,864 samples at every raster.
- All host parameters are 0..1 and mapped in `Controls.cpp`; options hold the element index;
  Shutter acts on the rising edge.
- **The clip is premultiplied** (Resolume's convention), and so is the output: the
  temperature is the premultiplied colour's luma (alpha 0 is 15 °C whatever its colour), the
  composite is colour = clip × (1 − Mix) + camera × Mix, alpha = a + (1 − a) Mix.
- `ScopedGLState` (`GLState.h`) wraps InitGL, ProcessOpenGL and DeInitGL: program, draw/read
  framebuffers, renderbuffer, textures on units 0-3, active unit, pixel alignment, viewport,
  blend, clear colour, VAO and array buffer all go back as the host left them.
- GLSL reserved words (`patch sample input output filter common active half layout flat
  packed`, `noise1`–`noise4`) must not be identifiers; `verify.sh` greps for them.
- Override `SetTextParameter` to return `FF_SUCCESS` for the About block, or no host can
  instantiate the plugin.
- `bolometer_core` is an OBJECT library: the plugin registers itself from a file-scope
  constructor nothing references.
- The macOS build must be universal. Check with `lipo`, never the build log.
- **Generated, never edited here:** `source/StoatworksAbout.h` (stoatworks-backend's
  `sync-about.py`, from the website's `projects.json`: the hook, the guide, page and repo
  links; with the User guide button the plugin declares 17 parameters) and `ATTRIBUTIONS.md`
  (`sync-attributions.py`, from the backend's `attributions/derived.json`). The issue forms
  are `sync-issue-templates.py`'s; `.github/FUNDING.yml` and `dependabot.yml` are the
  fleet's.
- `.github/workflows/`: `ci.yml` (macOS arm64 with `bmtest --list`, `--offline` and glslc;
  Windows x64 with vcpkg's GLEW and `tools/wincheck.ps1`, which loads the DLL as a host does)
  and `release.yml` (a `v*` tag publishes the universal bundle and the x64 DLL, zips, a dmg
  and an installer). Actions run because the repo is public; a private copy must never
  enable them. `wincheck.ps1`'s `-Params` moves whenever a control or the About block does.
- `~/Projects/resolume/bolometer`, public at github.com/stoatworks-labs/bolometer. The spec is
  `~/Projects/resolume/specs/SPEC-bolometer.md`.

## Browser demo
- `demo/` is served at https://bolometer-demo.stoatworks-labs.com/ by the Worker in
  `wrangler.toml` (a route, plus a proxied AAAA `100::` record for `bolometer-demo`: delete
  the record and the page goes dark while deploys stay green). `.github/workflows/deploy.yml`
  redeploys it on every push to main; by hand: `cf-run npx wrangler deploy`.
- `demo/shaders.js` and `demo/palettes.js` are copies. After changing a shader or a palette,
  run `python3 demo/tools/check_shaders.py --write`, then `python3 demo/tools/check_shaders.py`;
  `tools/verify.sh` fails on any drift, and on any change to the C++ `demo/port.js` came from.
- `demo/port.js` is a hand port of Model.h, Controls.cpp, Camera.cpp, Palettes.cpp's Build and
  Bolometer.cpp's CPU half: change it by hand with the C++, update the hashes
  (`check_shaders.py --hashes`), then run `demo/tools/crosscheck/crosscheck.py` (Chrome and a
  GPU; figures in AGENTS.md).
- `demo/vendor/` is the shared kit (`stoatworks-backend/resolume-demo`); never edit it.
- Keep the photosensitivity note at the top of the page.

## Diagnostics

`source/Diag.{h,cpp}`: log file only, no crash handler (this runs inside Resolume).

    ~/Library/Logs/bolometer/bolometer.YYYY-MM-DD.log
    %LOCALAPPDATA%\bolometer\logs\bolometer.YYYY-MM-DD.log

`BOLOMETER_LOG_DIR` overrides the folder. The folder is made with mkdir(2), one component at a
time, never a shell (a quote in the path broke v0.1.0's `mkdir -p`). InitGL opens the log;
inside Resolume the first constructor's preset install can open it first (`presetLog`), so
the constructor is not disk-free there.
