# MIDI Captain MINI 6 — Custom QC Bidirectional Firmware

## Goal

Replace PaintAudio's stock "Super Mode" firmware (`midicaptain6s.mpy`, a
closed compiled blob) on a MIDI Captain MINI 6 with hand-rolled CircuitPython
that adds **bidirectional** state sync with a Neural DSP Quad Cortex (QC)
Mini — something Super Mode cannot do natively (its `ledmode = [select]`
only tracks local button presses, never actual device state).

Specifically: the MINI 6 has 4 footswitches ("1", "2", "A", "B") mapped to
QC Gig View Page II patches (A2/B2/C2/D2). We want their LEDs to reflect
whichever Page II patch is *actually active on the QC* — including when
changed from the QC's own touchscreen or onboard footswitches, not just
from the MINI 6. This requires the QC to echo state back over MIDI, which
we've confirmed it can do via its "Preset MIDI Out" per-footswitch config.

The MINI 6 is also used for a second, unrelated rig (a laptop-based
multi-effects setup — see `supersetup/page1.txt`, page name `DRKG`) at
different times, never simultaneously with the QC. Since a custom
firmware has to fully replace stock `code.py` (see "Environment facts"
below), we can't keep both stock's multi-page support and the new QC
bidirectional behavior running side by side in the same firmware without
reimplementing every stock page in Python. Instead, `code_draft.py` is
designed as a **dual-boot selector**: it checks one switch at power-on and
either hands off to unmodified stock `midicaptain6s` (all pages, DRKG
included, exactly as they work today) or runs the new QC-only logic — no
re-flashing required to switch between the two rigs. See "SELECTOR" note
at the top of `code_draft.py` and `docs/PROTOCOL.md` for details.

## Current status

- Hardware pinout confirmed (see `docs/HARDWARE.md`).
- Protocol designed (see `docs/PROTOCOL.md`).
- Firmware written as `code_draft.py` and **fully bench-validated on real
  hardware 2026-07-05** — flashed to the device as `code.py` and in live
  use. All three original known unknowns (GP24/GP25 pin reservation,
  UART-vs-USB-MIDI, display driver assumptions) are resolved; see the
  dated bullets below and `docs/TESTING.md` for the checklist results.
- Design reviewed against the live `supersetup/page0.txt` config and the
  Quad Cortex mini manual (`docs/Quad Cortex Mini User Manual 4.0.0.pdf`,
  gitignored, kept locally for reference):
  - Forward direction (MINI 6 → QC) confirmed to replicate `page0.txt`'s
    CC mapping exactly, switch by switch.
  - Backward direction (QC → MINI 6) confirmed to match the intended
    behavior: any Page I scene selected on the QC (from any source) means
    no Page II scene is active on the MINI 6; any Page II scene marks the
    matching switch active. See `docs/PROTOCOL.md` for the full mapping.
    (What the LEDs *show* for active/inactive has since evolved — see the
    2026-07-05 scene-color/three-state bullet below; the CC 100 value
    mapping itself is unchanged.)
  - Confirmed via the manual that the QC has **no MIDI feedback for
    current Mode (Stomp/Scene/Preset) or Gig View open/closed state** —
    Preset MIDI Out only echoes the 8 Gig View scene footswitches. Switch
    "3" (Gig View) and switch "C" (Mode) remain locally-tracked/optimistic,
    same limitation stock Super Mode always had (not a regression).
  - Boot-state defaults decided: switch "3" LED defaults to closed, which
    matches the QC's actual boot behavior (Gig View is always closed on
    power-up). Switch "C" LED defaults to Scene, since the QC remembers
    its last-used mode across power cycles and is in Scene mode the vast
    majority of the time in practice; wrong in the rare case, self-corrects
    within 1-2 presses of "C". See `docs/PROTOCOL.md` for details.
- Preset-load LED staleness addressed, decided 2026-07-04: loading a
  different preset on the QC fires no CC 100 echo, so the MINI 6's LEDs
  would go stale at song-boundary preset switches. Fix: each live-used
  preset gets an On Preset Load message (CC 100, value 0) that clears the
  Gig View LEDs. Value 0 is a dedicated "zero out" semantic, kept distinct
  from the footswitch echoes (1-8) for unambiguous MIDI logs and future
  clear-state needs. (Since the 2026-07-05 three-state LED scheme, value 0
  does slightly more than 1-4: it also forgets the learned scene colors —
  see `docs/PROTOCOL.md`.)
- Static display added, decided 2026-07-04: QC branch now shows
  `wallpaper/wp5.bmp` (Neural DSP logo, 240x240) once at boot via
  `adafruit_st7789`/`adafruit_imageload`, purely so the screen doesn't look
  frozen/broken next to stock's live display when switching between modes.
  No PC/CC values, battery status, or other stock display info — user
  confirmed those aren't needed in QC mode. Bench-validated 2026-07-05
  after two fixes (rowstart=80, black-frame-first painting) — see the
  display bullets below.
- Bench-tested on real hardware, 2026-07-05: dual-boot selector, all six
  switches, LED indexing, outgoing MIDI (CC 39/40/41/42/46/47), incoming
  MIDI state echo (CC 100 round-trip both directions), preset-load clear,
  and 30ms debounce all confirmed working correctly, no code changes
  needed. This resolves known unknowns #1 (GP24/GP25 pin conflict — not an
  issue on this unit) and #2 (UART vs. USB MIDI — UART works as primary,
  no `usb_midi` fallback needed) from `code_draft.py`. Known unknown #3
  (display) was **not** clean on first flash: the logo showed but with a
  garbage band across the top and the image shifted down/boxed in — the
  classic symptom of a 240x240 panel needing a row offset. Fixed by
  setting `rowstart=80`; `reset=None` and `rotation=0` were both correct
  as guessed.
- Two follow-up changes after the `rowstart=80` reflash, decided 2026-07-05:
  1. **Boot selector flipped, confirmed working on hardware 2026-07-05:**
     QC is now the default firmware at power-on (nothing held); hold
     switch "A" (GP9) instead to load stock `midicaptain6s` for the DRKG
     rig. Previously it was the other way around (hold "C" for QC, default
     stock). This makes switch "A" the dual-purpose switch (selector once
     at boot, then its normal Gig View C2 / CC 41 press during QC
     runtime) — switch "C" is back to being solely the runtime Stomp/Scene
     toggle. Full button checkout passed on both boot paths. See
     `docs/HARDWARE.md` and `docs/PROTOCOL.md`.
  2. **Display noise-before-logo fix, RESOLVED 2026-07-05:** bench-observed
     a white pixelated screen (leftover GRAM noise) visible before the
     logo painted in. Working pattern, proven via a red-frame diagnostic
     build: `display.auto_refresh = False` immediately after display
     init, then an explicit `display.refresh()` after each `show()` —
     with auto-refresh enabled, a background refresh can be "in progress"
     on the bus, making a manual `refresh()` silently return without
     painting. `show()` alone never writes to the panel at all (the SPI
     write normally happens on displayio's background refresh timer).
     `auto_refresh` stays off permanently; the display is static after
     boot. Note: an earlier bench test of this exact pattern appeared to
     fail — the diagnostic proved that flash never took (un-flushed USB
     copy is the prime suspect). **Flashing lesson: eject the CIRCUITPY
     drive cleanly before power-cycling.** Residual, accepted for now
     (user decision 2026-07-05): a noise flash between power-on and the
     black frame remains — the backlight is on from power-up and nothing
     can paint until code runs. Reordering the QC branch so display init +
     black paint happen before the heavy imports was tried and bench-
     tested: **no meaningful improvement**, the window is dominated by
     CircuitPython's interpreter startup, not our import time. The
     reordering was reverted 2026-07-05 (user preference: keep the code
     lean) — display logic is back to a single block, retaining only the
     proven fixes: rowstart=80, auto_refresh off + explicit refresh(),
     black blank frame before the bitmap. Alternative paths are in the
     TO-DO list below.
- LED scheme evolved 2026-07-05, both features designed, implemented, and
  bench-confirmed the same day:
  1. **Per-preset scene colors (CC 101-104):** the QC teaches the MINI 6
     each switch's scene color — via On Preset Load messages and/or color
     CCs riding alongside the CC 100 scene echoes (Preset MIDI Out scene
     entries hold multiple message slots, confirmed in Cortex Control and
     configured on the live presets). Value 1-8 = QC picker palette,
     value 0 = forget.
  2. **Three-state LEDs:** Gig View LEDs are never fully off — bright
     scene color = active, dim scene color = inactive (`DIM_DIVISOR`,
     bumped 6 → 8 after bench review), white = color not learned since
     boot or the last CC 100 value 0 (which now also forgets colors; the
     original static green/red/orange/yellow defaults are retired).
  See `docs/PROTOCOL.md` for the full scheme.
- Dual-boot selector added 2026-07-04, flipped 2026-07-05 (see the
  follow-up bullet above): originally stock loaded by default with "C"
  held for QC; **current behavior is QC by default, hold switch "A"
  (GP9) at power-on for stock** `midicaptain6s`, unmodified, with full
  access to every existing supersetup page including DRKG. Switch "1" was
  ruled out for this since `boot.py` already claims it for USB drive mode.
  The selector switch is dual-purpose: read once at power-on for firmware
  selection, then (only in the QC branch) reused for its normal runtime
  function (Gig View C2 / CC 41).
- Code review of `code_draft.py` 2026-07-20; findings tracked in
  `TODO.md` at the repo root, all closed 2026-07-21. Fixes applied and
  bench-tested 2026-07-21: bounded MIDI drain (8 msgs/pass) with a
  256-byte UART receive buffer (a preset-load 5-CC burst could overrun
  the 64-byte default), guarded stock `midicaptain6s` import (falls
  through to the QC branch instead of dying at the REPL), and a 50ms
  settle delay on the six switch pull-ups before the `last_state`
  snapshot (prevents a phantom press at boot).
- **Bench discovery 2026-07-21: the QC keeps Gig View open across preset
  loads.** A review fix that reset `gig_view_open`/`next_press_is_stomp`
  on CC 100 value 0 was reverted the same day — it desynced switch "3"
  (dim LED, dead first press) whenever a preset loaded with Gig View
  open. Local optimistic state now deliberately persists across preset
  loads. The same observation re-proved CC 46 is a value-set (127 sent
  while open was a no-op, not a close), settling the review's open
  semantics question.
- Refactor 2026-07-21: the incoming-CC protocol and LED color logic
  extracted to `qc_logic.py` (`GigViewTracker`) — hardware-free, runs on
  desktop CPython, covered by 14 stdlib-only tests in
  `tests/test_qc_logic.py`. **Deployment now requires copying
  `qc_logic.py` to the device root alongside `code.py`.** Also added a
  loud CircuitPython 7.x version check at the top of `code_draft.py`
  (CP 9 removed `display.show()`/`displayio.FourWire`). The debounce
  predicate stays inline in the main loop (hot-path cost). Declined:
  `time.monotonic_ns()` migration — the unit is never powered long
  enough for float-resolution decay to matter.
- Repo hygiene 2026-07-21: MIT license added (as `LICENSE`); the stock
  vendor files `license/` (per-device key, `lis.dat`) and
  `lib/midicaptain6s.mpy` (stock app, embeds that same key) were removed
  from the repo and **scrubbed from git history** (history rewritten and
  force-pushed — old clones must be re-cloned). Both are kept locally,
  gitignored (`stock-license/` and `lib/midicaptain6s.mpy` on disk); the
  device's own copies are authoritative. Any full-filesystem restore
  must preserve the device's `lib/midicaptain6s.mpy` and `license/`.
- User has NOT yet updated PaintAudio firmware and does not plan to for
  this project — device is running whatever shipped with a MIDI Captain
  MINI 6 purchased before mid-2026 (Super Mode era, `key0`-`key5` config
  syntax, NOT the FW5.0 `key1/key2/key3/keyA/keyB/keyC` syntax). Firmware
  version specifics are not confirmable from the device itself (no
  documented on-screen version display was found).

- **Split Scene/Stomp support added 2026-08-26, bench-confirmed the same
  day, first flash, no code changes needed.** The QC's Hybrid Modes let
  footswitch columns split between scene-selecting and block-toggling
  duty; the original single-`lit_switch` radio model could not represent
  it, so no QC-side reassignment alone could have worked. Each of the
  four Gig View switches now carries a **role**, taught per preset via
  **CC 105-108** (0 = scene, 1 = stomp bypassed, 2 = stomp engaged,
  3 = toggle) — taught rather than hardcoded because the hybrid layout is
  user-arrangeable on the QC (scene row above stomp row, or swapped).
  Stomp switches latch independently and survive scene changes; CC 100
  values 1-4 are now interpreted against the column's role (scene column
  dims the scenes, stomp column is ignored — it's a different block than
  the Page II one shown). Entirely inside `qc_logic.py`; `code_draft.py`
  gained only docstring text. Tests: 14 → 29.
  - **Bench finding that overturned a design assumption:** touching the
    QC's *screen* to bypass a block DOES fire the Preset MIDI Out echo.
    The predicted "touchscreen changes desync the LED" drift source does
    not exist, so stomp tracking is much closer to ground truth than the
    press-inference model implies. Only a scene that itself changes a
    block's bypass state could still desync one; unobserved so far.
  - **Bench finding on CC 47, then settled against the manual:** on a
    rotation containing only a Hybrid Mode (no Preset mode), pressing
    "C" does nothing observable. **Modes Configuration is global**
    (user-confirmed 2026-08-26), not per-preset or per-bank, so switch
    "C" is inert *everywhere* while that configuration is loaded — but
    the configuration is user-editable, so it is **dormant, not dead**:
    reconfigure back to separate Scene and Stomp modes and CC 47
    addresses real slots again, with no firmware change. The user does
    this and wants the behavior kept. Leave "C" alone. Residual cost,
    accepted: its LED still alternates magenta/blue while the hybrid
    rotation is active, showing a mode the QC isn't in.
  - **QC manual 4.1.0 settles the mechanism** (`docs/` has the PDF,
    gitignored; its text layer is CID-encoded and does not extract, so
    quote from the page images): CC 47 addresses a **Mode Slot**, not a
    named Mode — value 0/1/2 = Slot 1/2/3, whose PRESET/SCENE/STOMP
    names are only defaults. Reordering modes does not renumber the CC
    values, and *"if a Mode slot is empty, MIDI messages will not recall
    any Mode."* Correct the older claim that 0/1/2 *are* Preset/Scene/
    Stomp — that holds only for a default configuration.
    - Do NOT restate the stronger claim that the hybrid is "reachable as
      neither value 1 nor value 2." With one mode in the rotation, a
      successful recall is as invisible as a rejected one; the bench
      cannot distinguish them without a MIDI monitor. CC 47 value 0
      (Slot 1) is untested and the hybrid may have shifted into it.
    - The real reason "C" is useless for mode selection is simpler than
      any MIDI limitation: **one mode in the rotation means nothing to
      select.** Hybrid-vs-default is a Modes Configuration edit, and CC
      47 only recalls from slots — no CC edits device configuration.
    - Manual also gives CC 46's exact thresholds (0-63 close, 64-127
      open), confirming the value-gated finding; CC 45 (Tuner) has the
      identical shape and CC 44 is Tap Tempo.

- **CorOS 4.2.0 reviewed 2026-12-16 (release notes only; no 4.2.0
  manual yet, nothing bench-tested).** No firmware change needed: none
  of our CCs (39-42, 46, 47 out; 100-108 in) are touched. Docs updated
  for the renames (Cortex Control → Quad Cortex Control; Preset MIDI Out
  "CC" → "CC Absolute"), the reorganised MIDI Settings, and the
  reserved incoming CC list now reaching 68 (new CC 63 preset step,
  CC 65-68 per-Grid-row bypass/gate/mute/solo). 4.2.0 adds no outgoing
  state messages, so the Mode/Gig View/color/bypass feedback gaps all
  remain. Full notes in `docs/PROTOCOL.md` "CorOS 4.2.0"; QC-side
  regression checklist in `docs/TESTING.md` §13 (not yet run).

## Environment facts (don't re-derive these)

- **Board:** Raspberry Pi Pico, RP2040. CircuitPython 7.3.1
  (`Adafruit CircuitPython 7.3.1 on 2022-06-22`, Board ID `raspberry_pi_pico`).
- **Stock `code.py`:** just `import midicaptain6s` — all stock logic is a
  single closed `.mpy`, not readable/hookable/extendable. A custom firmware
  must be a full replacement, not an extension.
- **`/lib` contents on device:** `adafruit_bitmap_font`,
  `adafruit_display_shapes`, `adafruit_display_text`, `adafruit_hid`,
  `adafruit_imageload`, `adafruit_midi` (source, readable), `adafruit_progressbar`,
  `adafruit_ticks.mpy`, `asyncio`, `midicaptain6s.mpy` (stock app — never
  import it except via the dual-boot selector's stock branch; present on
  the device and kept locally but NOT committed to the repo — it embeds
  the per-device license key),
  `neopixel.mpy`, `adafruit_st7789.mpy` (display driver, used by the QC
  branch for the static boot logo).
- **`boot.py`** on device uses `board.GP1` as the "hold at power-on to enter
  USB mode" switch — this is switch "1", confirmed independently and
  matches the community-sourced pinout below. Bench-discovered 2026-07-05:
  holding "1" enables the USB drive but does NOT prevent `code.py` from
  running — the device boots into the QC branch (the default) with the
  drive mounted at the same time, so files can be edited while the custom
  firmware is live. Earlier docs claimed holding "1" "never reaches
  code.py"; that was wrong and has been corrected.

## File inventory

- `README.md` (repo root) — comprehensive user-facing guide: prerequisites,
  cabling, flashing, QC-side configuration, behavior expectations, full
  CC/hex reference tables, troubleshooting. Keep it in sync when the
  protocol or behavior changes.
- `code.py` — in the repo this is still the stock one-liner (`import
  midicaptain6s`); on the device it has been replaced by `code_draft.py`'s
  contents since the 2026-07-05 bench testing.
- `code_draft.py` — the custom firmware, bench-validated on hardware
  2026-07-05, hardened 2026-07-21. Dual-boot: reads switch "A" once at
  startup — held loads stock `midicaptain6s` unmodified, otherwise
  (default) runs the custom QC bidirectional logic. Flashed to the
  device as `code.py`, together with `qc_logic.py`.
- `qc_logic.py` — pure Gig View protocol/LED logic (`GigViewTracker`),
  imported by the QC branch. Hardware-free by design so it runs on
  desktop CPython too. **Must be on the device root alongside
  `code.py`.**
- `tests/test_qc_logic.py` — desktop regression tests for the protocol
  (14 tests, stdlib only): `python3 tests/test_qc_logic.py`.
- `TODO.md` (repo root) — 2026-07-20 code-review findings with
  resolutions; all items closed (done, reverted-with-findings, or
  declined) as of 2026-07-21.
- `wallpaper/wp5.bmp` — Neural DSP logo (240x240, 4bpp indexed) shown by
  the QC branch at boot. A runtime dependency of `code_draft.py` on the
  device; display init is wrapped in try/except, so if it's missing or
  the driver assumptions are wrong, the error prints to serial and the
  firmware carries on without a screen.
- `docs/HARDWARE.md` — GPIO pinout, NeoPixel/UART pins, known risks
- `docs/PROTOCOL.md` — full MIDI CC scheme, both outgoing (MINI6→QC) and
  incoming (QC→MINI6 state echo)
- `docs/TESTING.md` — bench-test checklist to run before/during development
- `docs/*.pdf` — reference manuals (PaintAudio MINI 6, Neural DSP Quad
  Cortex mini, Super Mode) kept locally for lookup, gitignored (not
  committed — size and copyright)

## TO-DO

Active:

1. Further featureset ideas from the user (raised 2026-07-05). Split
   Scene/Stomp shipped 2026-08-26 — see the status bullet above.
2. After the QC is on CorOS 4.2.0, run `docs/TESTING.md` §13.
3. Open question from CorOS 4.2.0: could CC 65-68 (direct block bypass)
   make stomp-role presses deterministic? Blocked on the value mapping
   and on whether the QC echoes those messages — see `docs/PROTOCOL.md`
   "CorOS 4.2.0". CC 63 (preset step) is recorded as an option only:
   no switch is free for it, and "C" stays as it is (see below).
Closed 2026-08-26 — **switch "C" stays exactly as it is.** Two ideas for
repurposing it were raised and both declined by the user; recorded so
they are not re-proposed:

- **Give "C" an unrelated job** (Tuner on CC 45, value-gated identically
  to CC 46 so it would be a near-copy of the switch "3" logic; or Tap
  Tempo on CC 44, simpler still). **Declined:** the user already runs an
  outboard tuner live, and — the load-bearing reason — needs "C" to keep
  working normally whenever the QC is configured out of hybrid mode.
  "C" is dormant, not dead; it has a real fallback role.
- **"C" as a MINI 6-side Gig View page selector.** The MINI 6 only
  addresses Page II (CC 39-42), so flipping it to Page I would double
  its reach to all 8 QC slots with no QC cooperation needed.
  **Declined:** the user deliberately runs Page I on the QC and Page II
  on the MINI 6, and that split is the entire point of owning the
  MINI 6.

The one accepted residual: while a hybrid rotation is active, "C"
alternates its LED magenta/blue on each press, showing a mode the QC
isn't in. Cosmetic only.

Parked — boot-time display noise (revisit later, user decision
2026-07-05). The white pixelated flash between power-on and the black
frame is accepted for now; `code.py`-side fixes are exhausted (the window
is dominated by CircuitPython interpreter startup). Alternative paths not
yet tried:

- **`boot.py` early blank:** displays initialized in `boot.py` persist
  into `code.py`, and `boot.py` runs much earlier in the boot sequence —
  painting black there could cut the visible noise substantially. Risk:
  `boot.py` is shared with the stock path. Stock almost certainly calls
  `release_displays()` (it survives soft reloads), but it's a closed
  blob — needs a `boot.py` backup first and a careful stock-branch retest
  after. `boot.py` is present in the repo.
- **Backlight pin hunt:** the noise is only visible because the backlight
  is hardwired on from power-up. If the TFT backlight turns out to be on
  a controllable GPIO (not identified in the PySwitch pinout so far —
  see `docs/HARDWARE.md`), holding it off until the black frame is
  painted would eliminate the visible noise completely, including the
  interpreter-boot portion `boot.py` can't touch. Would need to confirm
  stock still manages its own backlight on the stock path.

Done (kept for context): supersetup backup (2026-07-04); flash + full
`docs/TESTING.md` checklist (2026-07-05); all three known unknowns
resolved (2026-07-05); debounce confirmed good at 30ms (2026-07-05);
per-preset LED color override via CC 101-104 designed, implemented, and
bench-confirmed across multiple banks/presets, first flash, palette
needing no tuning (2026-07-05) — see `docs/PROTOCOL.md` for the scheme;
three-state Gig View LEDs (bright = active, dim = inactive, white = color
not learned) fully bench-confirmed including the final dim level,
`DIM_DIVISOR = 8` (2026-07-05).
