# AGENTS.md: Bolometer

Read this before changing the camera (`Camera::Advance`, `weightsAt`, the FFC schedule), the
clock, the AGC (the histogram, the LUT and its damping), the halo, the narcissus, the drift,
the composite or the resize. `CLAUDE.md` has the commands; the spec is
`~/Projects/resolume/specs/SPEC-bolometer.md`, and it is kept in step with this repo (no
As-built section: where the build departed from the first draft, the spec was changed, and
[Where the build departed from the spec](#where-the-build-departed-from-the-spec) says how).

Public at github.com/stoatworks-labs/bolometer, released at **v0.1.0** on 2026-11-18.
**v0.1.1** reads a premultiplied clip as premultiplied (keyed edges at their true temperature,
the composite premultiplied in and out), puts the host's GL state back at load and unload as
well as per frame, makes the log folder without a shell, and adds six Arena-native presets
([Arena-native presets](#arena-native-presets-v011)). On macOS Resolume has only driven v0.1.1
through its REST API (the presets); v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 8 checks and failed none (2 skipped).

## The idea

**Every pixel is a tiny thermal mass with a 12 ms time constant. It is read out at the
export-limited 9 Hz, corrected by a calibration a shutter refreshes, and plateau equalisation
decides which colour each temperature gets.** Nothing is drawn: the stutter, the freeze, the
contrast that jumps, the halos, the stripes and the dark centre all follow from the camera's
mechanism, each from a datasheet's words (the spec quotes them).

## Decisions taken without asking (the brief says decide and write it down)

- **Identity.** `SW Bolometer`, `BO01` (checked free across `~/Projects` and `~/dev`), an
  effect, `com.stoatworks.ffgl.bolometer`, harness `bmtest`. One class, `BolometerPlugin`;
  host indices are the ParamIds, the About block last.
- **All time is on the CPU in double.** `Camera` holds the epoch, the sensor instants, the FFC
  schedule and the drift's age, and turns them into weights for the frame: the old state's,
  the clip's and the shutter's, each the exact integral of a first-order lag over a piecewise
  constant target. No time reaches a shader; the shaders see weights in [0, 1], d^m, the
  drift's amplitude and seed, and flags.
- **Two thermal evaluations a frame.** The readout is the bolometers at the latest sensor
  instant t_k (from the state at the last host frame, before it moves); the state is the
  bolometers at the host frame t_n. A frame with no new instant runs only the state pass and
  the composite.
- **The instants are k/f from an epoch**, k = ⌊(t − e) f + 10⁻⁶⌋: an instant that coincides
  with a host frame counts as at or before it. A Frame Rate change starts a new grid at the
  last host frame (whose readout is already shown); an FFC in progress keeps its time window.
- **The FFC's instants come from integers too.** The first starts at the first instant at
  least Shutter Interval after the epoch, each next one at the first instant at least Shutter
  Interval after the last one ended; a press starts one at the next instant. The freeze is the
  instants in [c, c + 23/26 s): ⌈23 f/26⌉ of them, 8, 27 and 54 at 9, 30 and 60 Hz.
- **The AGC's histogram is GL_POINTS into a 512 × 1 R32F buffer with additive blending**, one
  point per sample of a fixed 256 × 144 grid, so it counts the same 36,864 samples at every
  raster. R32F additive blending was the risk; it is exact on this GPU and on Apple's software
  renderer (`--agc` compares every bin with the card's own count). The histogram and LUT run on
  every readout frame in Manual too, so switching to Auto is warm.
- **The LUT holds each bin's ends** (C_{k−1}/N_T, C_k/N_T) in an RGBA32F row, damped as a
  whole by d^m toward the new target, m the sensor frames read out since the last update. A
  temperature at fraction u of bin k shows at the ends' mix.
- **The halo is an unsharp mask on the span's output** (Auto or Manual), before the 8-bit
  quantisation: two separable passes of explicit Gaussian weights, σ = 0.01 H, cut at ⌈4σ⌉ px
  and renormalised, the edge clamped (past the edge is more of the edge).
- **The narcissus and the drift are added to the readout**, in host pixels: the spot is centred
  on the frame, R = 0.15 H and b = 0.1 H; the drift's pattern is √½ (column variate + pixel
  variate), PCG-hashed with a seed that changes at each FFC's end.
- **The composite is premultiplied in and out** (from v0.1.1; v0.1.0 assumed straight alpha):
  alpha = a + (1 − a) Mix, colour = clip × (1 − Mix) + camera × Mix, the clip's colour as
  Resolume hands it, already premultiplied. At Mix 1 the camera's picture is opaque, as a
  camera's is; a transparent pixel of the clip is a cold one (15 °C). Mix 0 is a branch that
  hands the clip through. The temperature is the premultiplied colour's luma, which already
  carries the alpha (v0.1.0 multiplied by alpha again, so grey 0.8 at alpha 0.5 read 20 °C, not
  25 °C); a pixel with alpha 0 is cold whatever colour it holds. Looked at on two of
  Resolume's clips with real alpha (BattleWeapon_Tank_09 and Ethnik2), decoded premultiplied
  and checked in verify.sh.
- **Resize** resamples the thermal state and the shown frame bilinearly by hand (an explicit
  shader, not the driver's filtering) and never clears them. The histogram grid and the LUT
  do not depend on the raster and carry over untouched, as do the clock, the FFC schedule and
  the drift's age.
- **The clock** is ferrofluid's vote on seconds or milliseconds with fountain's fallback (after
  30 frames without a verdict, the step's size decides), by way of filings.
- **Shutter Interval's default is 30 s**, so a clip shows a shutter; the cores' own defaults are
  minutes.
- **No OpenFX port** (not required this round). The browser demo came after the release: see
  "Browser demo", below.

## How the defaults were chosen

Frame Rate 9 Hz is the idea; Shutter Interval 30 s, Span Auto, Level 27.5 °C, Width 25 K and
Mix 1 were set from the model. Drift, Narcissus, Plateau, Palette and Halo were chosen over
Resolume's bundled clips through `bmtest --pipe` at 480×270 and 30 fps, tiled into contact
sheets and looked at as stills (the script is not in the repo):

- **The palettes** over Ethnik2, BattleWeapon_Tank_09, NeonRoom2_32 and Metalive 01 at 2.5 s:
  the clip, White Hot, Ironbow and Rainbow. Ironbow read as a thermal camera at a glance;
  White Hot, the core's own 8-bit grey with no palette, read as a grey video effect on these
  clips. **Ironbow**, an aesthetic call (an open question below).
- **Plateau, Narcissus and Drift** over BattleWeapon_Tank_09 and Metalive 01 at 2.5 s and 28 s
  (just before the first FFC). The first draft (Plateau 7%, Boson's default; Narcissus 0.3 K;
  Drift 0.3 K a minute) was swamped: these clips' backgrounds are perfectly flat, black or
  transparent, one temperature, and plateau equalisation at 7% hands that one bin enough of
  the scale that the narcissus spot and half a minute of drift fill the frame and the subject
  goes pale. Narcissus 0.1 K and Drift 0.1 K a minute at 7% still lifted the background to
  stripes by 28 s; at **2%** the background goes dark, the stripes build visibly toward the
  FFC and the subject holds. 0.05 K, 0.05 K a minute and a 0.3% plateau hid the stripes
  almost entirely. Chosen: **Plateau 2%, Narcissus 0.1 K, Drift 0.1 K a minute**.
- **Plateau 7% against 2% and Halo 1 against 0.5** over FogAndDust_3, Galactucity_21 and
  IntoTheGlow_02 at 28 s (textured clips, with Narcissus 0.2 K and Drift 0.1 K a minute): 2% did
  not flatten them, and Halo 0.5 lost the ringing that makes the look. **Halo 1** stays.

These are looks, not measurements.

## The traps actually hit

- **The camera check's readout count was off by one**: it asked for more than 50 readouts in
  6.5 s at 9 Hz through one FFC, and there are exactly 50. It now computes the exact count
  from integers (the instants up to the last frame, less the ⌈23 f/26⌉ frozen) and requires
  equality.
- **A halo card's grey that is not a code.** g0 = 0.35 quantises to 89/255, biasing every pixel
  of the plateau by 0.00098 and the one-sided sums with it. The card's two levels are now
  exact codes (89/255 and 166/255).
- **The provisional defaults swamped the demo clips** (above): a default must survive the
  bundled clips, the fleet's rule, and the flat backgrounds of Resolume's Shop74 clips are the
  worst case for histogram equalisation.
- **Diag.h said six shaders**, filings' count; the plugin compiles nine programs.
- **The shutter check printed "frames" for sensor instants** in its output; it says instants
  now. A small thing, but the claim is about instants, not host frames.
- **zsh has no PIPESTATUS** and **macOS has no timeout**: the pipe checks run under bash, the
  mutants under perl's alarm, as in filings.
- **The FFGL SDK warns** (FFGLUtilities.cpp, an implicit int → float); verify.sh ignores
  warnings under external/ffgl only.

### Found for v0.1.1

Each was a real defect except the last, and each has a check that fails on v0.1.0's code.

- **Resolume hands an effect its clip premultiplied**, and v0.1.0 read it as straight: the
  temperature took the alpha twice (a half-transparent edge a quarter as warm), and the
  composite divided by alpha, so with Mix below 1 the output was straight alpha in a
  premultiplied pipeline, up to 127 codes of colour over its alpha on BattleWeapon_Tank_09.
  `--thermal` now feeds grey 0.8 at alpha 0.5 as 0.4 (v0.1.0: 20.00000 °C), `--alpha` checks a
  premultiplied ramp, and verify.sh decodes the real clips with `premultiply=inplace=1` and
  fails on any channel more than a code over its alpha.
- **`SavedGLState` missed half of what the passes touch.** The program, the read framebuffer,
  the renderbuffer and the textures on units 0–3 came back as the SDK's helpers leave them (0),
  not the host's, and InitGL (the palette upload at an unpack alignment of 1) and DeInitGL were
  not guarded at all. `ScopedGLState` (`GLState.h`) now saves and restores program, draw and
  read framebuffers, renderbuffer, textures on units 0–3, active unit and pack/unpack alignment
  as well, in InitGL, ProcessOpenGL and DeInitGL. `--glstate` runs three frames, DeInitGL,
  InitGL and a frame more under a dirtied host, and names what didn't come back.
- **Diag made its folder with `std::system( "mkdir -p '...'" )`**: a quote in the path ended
  the shell's quoting, so no folder and no log. It is mkdir(2), one component at a time, now.
  The constructor never calls `diag::init` for its own sake, but inside Resolume the first
  instance installs the presets and `presetLog` opens the log for that line: don't write that
  the constructor touches no disk. `--diag` times the process's first constructor (38.7 µs,
  1 ms budget) and makes the log through a path with a quote and a space.
- **Repeat draws were already safe** (all time comes from the host's clock, nothing counts
  calls), but nothing proved it. `--redraw` draws every frame three times at one SetTime and
  compares with once; three negative controls count per call and are caught.
- **Harness traps.** `--diag` must be the first thing in its process to construct the plugin
  and open the log, so it runs in a process of its own (verify.sh and `--all` arrange it).
  An option must not share a name with a check flag: `--repeat N` is the option, so the check
  is `--redraw`. A `tools/mutate.sh` target cannot contain `|` (the fields are split on it), so
  mutants 1 and 26 target shorter strings now.

## Verified, and assumed

Verified for v0.1.1, by `OXBOW=... tools/verify.sh` on 5 December 2026 (M4 Max), all green:
the 16 checks at both rasters and on the software renderer, `--offline`, the pipe, the output
alpha on the two clips (colour at most 0 codes over alpha), repeat draws (600 frames once and
three times, identical bytes), 40 negative controls, 27 mutants, the sweep (0 dead), oxbow, the
"Arena presets" step and the bench (now 720p, 1080p and 2160p, and a Halo 0 row). Arena 7.29
on this Mac has loaded v0.1.1 over its REST API, listed and recalled every preset exactly and
drawn each as a still on a test picture (a contact sheet); no more than that.

Verified, by `OXBOW=... tools/verify.sh` on 16 November 2026 (numbers in README's Status):
every claim in the table there, the picture checks at 1280×720 and 320×180 on this Mac's GPU
and every one again on Apple's software renderer at 320×180; the output alpha on two of
Resolume's clips; the negative controls and mutants; the sweep; the bundle universal, signed
ad hoc, read and rendered by oxbow; verify.sh failing (exit 1) with no oxbow.

Assumed: T = 15 °C + 25 K × luma × alpha; a signal linear in T; τ = 12 ms (Lepton); D = 23/26 s
and the shutter opening 3/26 s before its end; the shutter at 27.5 °C; drift linear in age at
Drift's rate, half in the columns, capped at 600 s; the narcissus spot's R and b; σ = 0.01 H;
the damping's first-order form per sensor frame; LeptonModule's palettes standing in for FLIR's.

In Resolume (18 November 2026, README's Status has the numbers): the fleet's Arena gate on
win-lab (Arena 7.27.1, software rendering) with `plugin-bench/arena/expect/bolometer.json`, 8
passed, 0 failed, 2 skipped, all 10 valued controls live, Frame Rate, Shutter Interval and
Shutter recorded inert (a still carrier can't show them); and Arena 7.29.0 on this Mac over
REST, one layer on top of the open show with a still of the card, snapshot diffs for every
control, drift growing on Arena's clock and a REST Shutter press wiping it.

Not done: a show, real footage or a GPU on Windows in Resolume; comparing with a real thermal
camera; an OpenFX port; watching any preset move. v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 8 checks and failed none (2 skipped). The
user guide is `docs/USER-GUIDE.md`. Windows is built by
CI, and `tools/wincheck.ps1` loads the DLL as a host does.

## Would this hold on another rasteriser, at another raster?

One line per check.

- `--camera`: no GL; double arithmetic against RK4 at steps of at most 20 µs.
- `--instants`: no GL; integers against the camera's double.
- `--thermal`: yes; per-pixel float32 arithmetic, and τ is read from the state, not the
  picture. Passes on the software renderer.
- `--clock`: the change sets are state and hold anywhere; the pictures at 4.99e8 ms are
  bit-identical on this GPU, and 1 code apart in 2 of 12 cases on the software renderer, hence
  the tolerance of 1 code.
- `--shutter`: yes; change sets from the picture, the bolometers from the state.
- `--agc`: yes on any driver whose additive R32F blending is exact for integer counts below
  2²⁴ (both this GPU and the software renderer are); the stripe card's populations are exact on
  the fixed grid at any raster.
- `--manual`: yes; the tolerance is the 8-bit rounding.
- `--halo`: yes; the expected sums are computed from the kernel at the raster checked (σ 7.2 px
  at 720p, 1.8 px at 180p) and the tolerance is half a code a pixel, summed.
- `--narcissus`: yes; the chord sum is evaluated at the pixel centres of the raster checked.
- `--drift`: yes, statistically; the tolerances are 4 standard errors from the uniform
  variates' fourth moment at the raster checked (wider at 320×180).
- `--palette`: yes; exact 8-bit lookups.
- `--alpha`: yes to float32; Mix 0 is a texelFetch and a copy.
- `--resize`: yes at its three rasters; the held frame is compared bit for bit, which a
  bilinear resample of an RGBA8 buffer at another driver might not keep.
- `--glstate`: state the plugin puts back, on any driver that reports it.
- `--diag`: no GL in the claim; a wall-clock time against a 1 ms budget a shell's fork and exec
  exceeds, and a folder on disk.
- `--redraw`: yes; byte equality of one driver against itself.

## Tolerances and where they come from

| check | tolerance | source |
| --- | --- | --- |
| camera | 1e-6 K, readouts exact in number | double against an RK4 whose own error is far below; measured 1.5e-12 K |
| instants | 0 disagreements | integers |
| thermal | 1e-4 K; τ to 1e-3 of itself | float32 resolves 3.8e-6 K at 35 °C; 10× float32's bound on τ at a 0.01 K residual |
| clock | 0 frames; instants to 1e-5 s; pictures 1 code | integers; a host frame is 7–42 ms away, so 1e-5 s separates instant from frame; the software renderer's measured 1 code |
| shutter | 0 frames; 1e-4 K | integers; float32 at the shutter's 27.5 °C |
| agc | 0 counts; 0.5 code; 1e-3 on the damping ratio | exact counts; the 8-bit output's rounding; 8× float32's bound at a 1e-3 distance |
| manual | 0.5 code | the 8-bit output's rounding |
| halo | half a code a pixel, summed over the sum's pixels | the 8-bit rounding of the picture the sums are read from |
| narcissus | 1e-4 K inside, 1e-5 K outside, 1e-3 N on the profile, 0.01 px centroid | float32; the chord sum's own error (3.8e-7 K) is far below |
| drift | 1e-4 on linearity; 4 standard errors on the rate, the column share, the correlation and the cap | the uniform variates' fourth moment (9/5) over the raster's columns and pixels |
| palette | exact | 8-bit tables |
| alpha | 1e-5; Mix 0 bit-exact; on Resolume's clips 1 code | float32; a copy; 127.5 + a/2 is a half code |
| resize | 1e-4 K; 0 values; 1e-6 on the transfer | float32; a copy; float32 |
| diag | 1 ms for the first constructor | a shell's fork and exec is milliseconds; the parameter table µs |
| redraw | 0 frames different | the same draw at the same host time |
| glstate | 0 items changed | API state, compared item by item |

## The negative controls and mutants

`bmtest --negative`, each wrong model required to fail (checks failed of those run):

| check | wrong model | failed |
| --- | --- | --- |
| camera | τ 15 ms | 3 |
| camera | the lag stepped by a fixed alpha a host frame, tuned for 60 fps | 3 |
| camera | an FFC of 1 s | 3 |
| camera | the readout taken at the host frame, not the sensor instant | 2 |
| instants | a sensor frame every round(60/f) host frames | 1 |
| instants | the freeze held for round(60 D) host frames | 1 |
| instants | no freeze: sensor frames read out through the FFC | 1 |
| thermal | τ 15 ms | 8 |
| thermal | the lag stepped by a fixed alpha a host frame, tuned for 60 fps | 6 |
| thermal | a transparent pixel keeps its colour's temperature | 2 |
| clock | the host's clock read in single precision | 26 |
| clock | a sensor frame every round(60/f) host frames | 20 |
| clock | the readout taken at the host frame, not the sensor instant | 14 |
| shutter | no freeze | 14 |
| shutter | the freeze held for round(60 D) host frames | 8 |
| shutter | an FFC of 1 s | 14 |
| agc | no plateau: plain histogram equalisation | 2 |
| agc | the plateau applied to the cumulative histogram | 2 |
| agc | the transfer damped by 0.85 a host frame | 2 |
| agc | no damping | 4 |
| manual | Width read as a half-width | 2 |
| halo | the Gaussian 1.5× wider | 4 |
| halo | the unsharp mask's sign flipped | 4 |
| narcissus | its radius in frame widths | 2 |
| narcissus | removed by an FFC | 2 |
| narcissus | off centre by 0.05 H | 2 |
| drift | growing as √age | 2 |
| drift | the age never reset | 2 |
| drift | the pattern all per pixel, no column part | 2 |
| drift | an FFC keeps the pattern | 2 |
| drift | the age never capped | 2 |
| palette | an index off by one | 2 |
| palette | the table reversed | 2 |
| redraw | a sensor frame every round(60/f) host frames, a frame counted per call | 2 (at 320×180) |
| redraw | the lag stepped by a fixed alpha a host frame, per call | 2 (at 320×180) |
| redraw | the freeze held for round(60 D) host frames, per call | 2 (at 320×180) |
| alpha | the clip's alpha handed through | 2 |
| alpha | a transparent pixel keeps its colour's temperature | 2 |
| resize | a new raster starts from cleared buffers | 1 |
| resize | a new raster re-primes the AGC | 1 |

The three `--redraw` rows are v0.1.1's: 40 in all. `--glstate` and `--diag` have no negative
control; v0.1.0's code fails both (README's Status says what it left changed).

`tools/mutate.sh`, 27 one-character mutants, each built arm64 and run at 320×180 under a 300 s
alarm, all caught, by the check named:

| # | mutant | caught by |
| --- | --- | --- |
| 1 | GLSL: the clip's temperature below the low end, + → − | `--thermal` |
| 2 | C++: the lag's weight on the last state growing, − → + | `--thermal` |
| 3 | GLSL: the readout weighs the clip by the last state's weight, y → x | `--clock` |
| 4 | C++: an instant on a host frame counted after it, + → − | `--clock` |
| 5 | C++: the clock-unit fallback upside down, < → > | `--clock` |
| 6 | GLSL: the bolometers weigh the shutter by the clip's weight, z → y | `--shutter` |
| 7 | C++: the shutter opens 3/26 s after the FFC ends, − → + | `--shutter` |
| 8 | C++: the next FFC scheduled before the last ended, + → − | `--shutter` |
| 9 | GLSL: the AGC grid reads the next pixel column, 1 → 2 | `--agc` |
| 10 | GLSL: the histogram's bins counted from −5 °C, − → + | `--agc` |
| 11 | GLSL: the cumulative histogram counted from the top, < → > | `--agc` |
| 12 | GLSL: the damping toward the sum of the transfers, − → + | `--agc` |
| 13 | GLSL: the level inside a bin from the sum of its ends, − → + | `--agc` |
| 14 | C++: the AGC's damping 0.95 a sensor frame | `--agc` |
| 15 | GLSL: Manual multiplies by Width, / → * | `--manual` |
| 16 | GLSL: the 8-bit output rounded at 0.4 | `--manual` |
| 17 | GLSL: the halo's Gaussian narrower (−0.6/σ²) | `--halo` |
| 18 | GLSL: the unsharp mask adds the blur, − → + | `--halo` |
| 19 | GLSL: the discs' overlap with the wrong triangle term | `--narcissus` |
| 20 | C++: the narcissus centred at 0.6 of the width | `--narcissus` |
| 21 | GLSL: the drift's pattern 14% too strong | `--drift` |
| 22 | C++: the drift falling with age, * → / | `--drift` |
| 23 | C++: Black Hot one level off | `--palette` |
| 24 | C++: Ironbow's interpolation rounded at 0.4 | `--palette` |
| 25 | GLSL: the camera takes alpha away over a clear clip, + → − | `--alpha` |
| 26 | GLSL: the clip's share of the mix doubled, 1 → 2 | `--alpha` |
| 27 | GLSL: the resample reads x from y | `--resize` |

## The sweep's honest list

`python3 tools/sweep.py --bare` (no per-control context): **3 of 12 controls are dead**, and
that is the design. Shutter Interval shows only once an FFC has started, and a bare render is
3 s, shorter than the shortest interval (5 s); Level and Width act only in Span Manual. With
the sweep's normal contexts (320 frames for Shutter Interval, Manual for Level and Width, 90 s
at 2 fps with the FFC off for Drift) all 12 change the picture. Drift is alive even bare (3 s
of 1 K a minute shows at a 2% plateau).

## Where the build departed from the spec

The spec was written first and has been changed to match each of these:

- **Defaults:** Plateau 2%, not Boson's 7%; Palette Ironbow; Drift 0.1 K a minute; Narcissus
  0.1 K; Halo 1 (the spec left the last four to the demo clips).
- **The composite's colour** is clip × (1 − Mix) + camera × Mix on premultiplied colour (from
  v0.1.1; v0.1.0 used the straight-alpha form, (clip × a × (1 − Mix) + camera × Mix) / alpha),
  with alpha = a + (1 − a) Mix: over a transparent pixel the clip contributes nothing to mix.
- **A Frame Rate change** starts its grid at the last host frame, not the frame that sees the
  change.
- **The checks as built:** `--camera` (RK4) and `--instants` (integers) are the offline checks;
  `--thermal` reads τ from the state at four host rates and the settled temperatures (the
  readout's instant is `--clock`'s); `--agc` measures 7% and 100% on a stripe card and the
  damping, not projection at 10⁻⁵ or the contrast jump; `--halo` reads an edge's net overshoot,
  one-sided sum and first moment, not a disc's second moment; `--narcissus` compares the whole
  profile with a chord-by-chord sum; `--drift` adds the cap and a new pattern after an FFC;
  the negative controls are the 40 above (the FFC's wrong length is 1 s, the halo's wrong width
  1.5×).
- **The pictures at 4.99e8 ms** are bit-identical on this GPU (measured); the check allows a code
  for the software renderer, where 2 of 12 cases differ by one.

## Browser demo

https://bolometer-demo.stoatworks-labs.com/ (`demo/`, the Worker in `wrangler.toml`: a route,
plus a proxied AAAA `100::` record for `bolometer-demo` made through the API on 2026-11-18;
delete the record and the page goes dark while deploys stay green). `deploy.yml` redeploys it
on every push to main.

- **What is the plugin's and what is not.** `demo/shaders.js` and `demo/palettes.js` are
  spliced from `Shaders.cpp` and `Palettes.cpp` by `demo/tools/check_shaders.py --write`;
  `tools/verify.sh` runs the check, which fails on a changed character in a piece, a palette
  or the BSD notice, on a change to how the pieces are joined, on a uniform `port.js` never
  names or hands to `.set()` as a float when it is an integer, and on any change to the C++
  `port.js` was translated from (SHA-256 of Model.h, Controls.{h,cpp}, Camera.{h,cpp},
  Palettes.cpp's Build and ten Bolometer.cpp functions; `--hashes` prints new ones once a
  reader has carried a change across). `demo/port.js` is that translation, by hand; the page
  says it is a port only a reader checks. `demo/plugin.js` is the page: the panel, the
  harness's card in GLSL (the default clip), the line under the picture, 13 presets of its own
  and `window.bolometerDemo` for the crosscheck.
- **The one line the page adds to the GLSL:** `precision highp sampler2D;` in the histogram's
  vertex stage. The kit's `port()` raises only float and int there, and ES 3.00 reads a vertex
  sampler2D at lowp, which a phone GPU could honour and bin the temperatures coarsely.
  check_shaders.py pins it. Checked on a desktop GPU only.
- **The clock** is the kit's (rAF deltas capped at 0.1 s, still while paused) handed in by
  SetTime every frame. The vote on seconds or milliseconds is not ported: the page hands
  seconds, as bmtest does (`SetClockScaleForTest( 1.0 )`), so the camera does not restart a
  few frames in as it would in Arena. Restart sends the clock back to 0 and the camera primes
  on a clock that ran backwards, as the plugin does. Paused, nothing is read out, so every
  control but Mix shows on Play or Step.
- **Shutter** (FF_TYPE_EVENT) is a kit toggle the page releases after one frame.
- **Alpha:** the kit's clips are premultiplied, and from v0.1.1 so is the plugin's input and
  output, so the page shows what Resolume would; only the Shape on transparency clip has any.
  Said on the page.
- **v0.1.1:** `demo/shaders.js` regenerated; the PORTED_FROM hashes updated for the
  constructor (the host-only preset install: nothing for `port.js`) and InitGL (GL state only).
  The crosscheck below is v0.1.0's and was **not re-run** (it needs Chrome by hand); its Mix 0.5
  row will change with the premultiplied composite.
- **Crosscheck** (`demo/tools/crosscheck/crosscheck.py`, by hand: needs Chrome and a GPU), M4
  Max, macOS 26.4.1, Chrome 157 (ANGLE on Metal) against bmtest's GL 4.1, 18 November 2026,
  320×180 unless named, every frame of each run compared:

  | case | frames | identical | max | readouts, FFCs |
  | --- | --- | --- | --- | --- |
  | defaults, 30 Hz, the three other palettes, Manual, Plateau 7% and 100%, Halo 0 and 3, a Shutter press, Shutter Interval 5 s with Drift 1 K/min (30 fps), Frame Rate cued 9 → 60 → 30 Hz, Palette and Span cued, host 24 and 144 fps, the defaults at 640×360 and 1280×720 | 24 to 216 each | **100%** (18 cases) | **0** | all the same |
  | Narcissus 2 K + Drift 1 K/min | 120 | 99.9999% (one pixel in each of 6 frames) | 1 | same |
  | 60 Hz | 120 | 100.0000% (one pixel of frame 69) | 2 | same |
  | Mix 0.5 | 90 | 68.41% | 1 | same |

  The 60 Hz pixel is one 8-bit code apart before the palette, which Ironbow shows as two
  levels of green. Every Mix 0.5 difference was checked to be an exact half-way tie: on frame
  0, all 22,455 differing channels are where the clip's code plus the camera's is odd, the
  other 66,017 channels are exact on both sides, bmtest rounds every tie up and the page 21% of
  them down (its float lands an ulp below the half). Handing the page the clip as bmtest holds
  it (`--input float`, RGBA32F codes / 255) changes no figure, so it is arithmetic, not the
  clip's representation. The tool's strict test (max 1, 99% identical) therefore reports these
  two as FAIL; neither is a port bug. The table matches `bmtest --list` (12 controls, names,
  kinds, defaults) and bmtest accepts all 9 option elements by name; every uniform is set, no
  GL error. The page's card is within one code of the harness's everywhere (95.3% identical: a
  float port of a picture drawn in double). Negative controls, all caught: Plateau one step
  (0.001) off, max 7; Halo one step, max 7; Level one step (Manual), max 21; the clock 1 ms
  early, max 255; frame 19 dropped, max 225. Not covered: a raster change (the resample pass),
  which `--pipe` cannot make.
- **Flashes on the page:** its default view (the harness's card at the defaults, 960×540,
  rendered through `window.bolometerDemo` into an RGBA8 target at 60 fps on the page's clock,
  40 s through the FFC at 30 s, written lossless and run through xenon's `flashcheck.py`): 0
  transitions over the whole frame, 2 (one flash) in the worst window in 40 s. 60 Hz the same;
  Rainbow 0; every preset over 12 s, 0.

## Arena-native presets (v0.1.1)

Six presets in Resolume's own preset menu, written by the fleet kit
(`~/Projects/infrastructure/stoatworks-backend/resolume-presets/`): Export Ironbow (the
defaults), Crisp White Hot (shutter 60 s, Drift 0.05, 7% plateau, White Hot),
Black Hot Patrol (Black Hot, Halo 2), Tired Core (shutter Off, Drift 1 K/min, Narcissus
1 K, plateau 0.5%), Lab Rainbow (Manual) (Manual at 25 °C, about 13 K wide, Rainbow,
shutter 120 s, no drift, narcissus or halo) and Hard Halo (9 Hz, shutter 10 s, Drift 0.5,
Narcissus 0.5 K, Plateau 1, White Hot, Halo 3). Every one sets Frame Rate, Shutter Interval,
Drift, Narcissus, Span, Plateau, Level, Width, Palette and Halo; Level and Width only act in
Manual, Plateau only in Auto. Ledger keyed `BO01`
(`arena_presets_embed(bolometer_core … BO01)`).

- **There is no Preset control, so every preset is Arena-only and `presets/arena.json` is
  written by hand.** Values are the host's 0..1 (`Controls.cpp` maps them: Shutter Interval and
  Plateau and Width are geometric, so 0.4376 is 30 s and 0.6602 is 2%). Edit it, then run
  `python3 ~/Projects/infrastructure/stoatworks-backend/resolume-presets/arena_presets.py build <worktree>`,
  which writes `presets/arena/**.xml`. `cmake/ArenaPresets.cmake` compiles that in, so commit
  both: the build needs nothing but CMake. verify.sh's "Arena presets" step runs the kit's
  `build . --check` and fails if the XML is stale; it is skipped loudly when the kit is missing
  (`ARENA_PRESETS_KIT` overrides the path).
- **Choices are written by option NAME** ("9 Hz", "Manual", "Ironbow"), looked up in
  `presets/arena-schema.json`'s stored values, never by position.
- **`keep` (no preset touches them):** Mix and Arena's Opacity. **Shutter** is an event (a
  button): a preset can't press it. The About block is text and buttons: never carried.
- **Against a running Arena:** `arena_presets.py harvest <worktree>` re-reads the control list
  into `presets/arena-schema.json` (redo it when a control changes); `check` and `shots` need
  Arena restarted on the new build, because it reads the preset folder once, at startup.
- **The install:** the constructor calls `installBundled` once per process, only inside Arena
  or Avenue, with `presetLog`, which opens the log itself (mkdir(2)) so the line isn't lost
  before InitGL. It replaces only a preset it wrote and the user hasn't edited, and never
  deletes one, so a renamed or dropped preset stays on users' disks: keep the names stable.
  `STOATWORKS_ARENA_PRESETS=off` stops it. `source/ArenaPresets.{h,cpp}` and
  `cmake/ArenaPresets.cmake` are vendored by the kit's `sync.sh`: fix the master, never here.
- Names are file names: Arena drops commas from a listed name, and the kit's `build` refuses
  one.
- **Flashing.** The plugin draws none of its own: the calibration freeze holds the last frame
  and the AGC is damped. The only sudden events are calibration ends, one per Shutter Interval
  + 0.88 s (Hard Halo ≈ 0.09 Hz; Tired Core none). A strobing clip passes through, sampled at
  the readout rate (at most 4.5 flashes a second at 9 Hz). Every preset runs at 9 Hz:
  30 and 60 Hz went over the line in the guide's flash table on the two dark flickering clips
  (the gain re-ranges fast enough to follow the flicker), so no preset picks them.
- In Arena 7.29 on macOS all six were listed, recalled exactly and drawn as stills, never
  watched moving.

## Open questions

- **The default palette.** Ironbow reads as "thermal camera" at a glance; White Hot is the core's
  own 8-bit grey, with no palette applied. Which should a clip open in?
- **Plateau 2% against Boson's 7%.** 2% was chosen because Resolume's clips have perfectly flat
  backgrounds; on a busy clip 7% may look more like the real core. Keep the departure?
- **The output alpha.** At Mix 1 the camera's picture is opaque, as a camera's is, so a clip with
  alpha becomes a rectangle with the transparent parts cold. The alternative is to keep the
  clip's alpha (a thermal look on the layer's shape only). Which does a VJ want?
- **No temporal noise (NETD).** The picture is still between readouts and noiseless within one;
  a real core's frame-to-frame noise (its NETD) would show in Manual at a narrow Width. Add it?
- **Narcissus and drift on synthetic, perfectly flat backgrounds.** Equalisation makes a flat
  background show every millikelvin, so on Resolume's clips the drift's stripes and the spot
  appear where no real scene would be that uniform. Is that the look, or should flat regions
  be held back (a real core's AGC has tail rejection and a max gain, both left out)?
- **Luma of the encoded values** is the temperature (equal steps of apparent brightness are
  equal steps of temperature). Linear luminance would put more of the scale into the
  highlights. Keep encoded?
- **The drift and the narcissus are in host pixels**, so the stripes are finer at 4K than at
  720p; a real core's pixels are a 160 × 120 or 320 × 256 grid. Should the drift be on a sensor
  grid instead?
