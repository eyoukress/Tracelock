# TraceLock

**Leak-proof, leak-traceable exam paper distribution.**
FAR AWAY 2026 · Themes: Examinations + Agentic & Autonomous Systems

Paper leaks (NEET, SSC, UP Police and others) wreck exams for millions of
students every year. TraceLock attacks the problem from both sides: a paper is
**unopenable before exam time**, and **every leaked photo points back to the
exam centre it came from** — without a single innocent centre ever being
wrongly accused.

---

## What it does

1. **Per-centre invisible fingerprinting.** Every centre gets a visually
   identical PDF. A 32-bit frame (8-bit sync + 16-bit centre ID + 8-bit CRC)
   is hidden in the *relative widths of adjacent inter-word gaps* (±1.15 pt,
   about 0.4 mm). Each bit is carried by the *sign* of a gap-pair difference,
   so scale, perspective and lens distortion — which affect neighbouring gaps
   almost equally — cancel out, and the bit survives a phone photo.

2. **Line-anchored redundancy.** Each bit's slot comes from its position,
   `slot = (7·line + pair) mod 32`, so one mis-read line can't desynchronise
   the rest of the page. The payload repeats ~5–6× per page and is recovered
   by per-slot majority voting plus a soft-decision CRC repair step.

3. **Time-locked distribution.** Each fingerprinted PDF is sealed with
   AES-256-GCM, the release time bound in as authenticated data. The key sits
   in escrow and releases only at exam time — before that the file on every
   centre's machine is mathematically unopenable.

4. **Tracing a leak.** Feed in a photo of the leaked paper. An OpenCV pipeline
   (illumination flattening → Otsu → despeckle → deskew → line and word-gap
   segmentation → differential decode) recovers the centre ID in a few seconds.

---

## Measured results — reproduce them yourself

Every number below is printed by `tests/test_robustness.py`. Nothing is
hand-entered. Leaks are simulated phone photos (render → perspective → tilt →
uneven lighting → sensor noise → JPEG), 16 random leaks per condition across
24 centres.

| Condition | Settings | Traced | No-decode | **Wrong centre** |
|---|---|---|---|---|
| Decent shot | 200 dpi, 1.6° tilt, JPEG 72 | 16/16 | 0 | **0** |
| Careless shot | 170 dpi, 3.0° tilt, JPEG 60 | 16/16 | 0 | **0** |
| Bad shot | 150 dpi, 4.0° tilt, JPEG 50 | 16/16 | 0 | **0** |
| Terrible shot | 120 dpi, 5.0° tilt, JPEG 40, heavy noise | 3/16 | 13 | **0** |
| 40-leak sweep | @ careless settings | 40/40 | 0 | **0** |

**How to read this honestly.** Down to a realistic "bad phone photo" (≈150 dpi,
4° tilt, JPEG 50) tracing is perfect. Push past that into a deliberately
punishing regime (120 dpi, heavy noise) and it mostly **declines to decode**
rather than guessing — only 3 of 16 traced. That is the design working as
intended: the failure mode is *no answer*, never a *wrong answer*. Across all
88 simulated leaks here, the system accused the wrong centre **zero times**,
because a false trace has to fool 16 sync + CRC check bits at once.

Sub-150-dpi robustness is the headline item on the roadmap, not a solved claim.

---

## Run it

```bash
pip install -r requirements.txt
python3 demo.py                  # end-to-end: generate → seal → leak → trace
python3 tests/test_robustness.py # reproduce the table above
```

## Repo structure

```
tracelock/encoder.py     32-bit frame (sync + centre ID + CRC-8) and slot mapping
tracelock/generator.py   fingerprinted PDF generation via inter-word gap coding
tracelock/timelock.py    AES-256-GCM seal / unseal with time-based key escrow
tracelock/decoder.py     photo → centre ID (OpenCV pipeline + soft CRC repair)
demo.py                  one-command end-to-end demonstration
tests/test_robustness.py the benchmark that produces the results table
```

---

## How the pieces actually work (so you can explain them)

- **Why gap *differences*, not absolute gaps?** A photo rescales and warps the
  page, so absolute pixel gaps are meaningless. But two neighbouring gaps get
  warped almost the same amount, so the *sign* of (gap A − gap B) is preserved.
  One bit per pair, robustly.
- **Why the CRC *and* a sync word?** CRC alone is linear — a 1-bit rotation of a
  valid codeword is still valid (for a different ID), which would let a shifted
  read silently name the wrong centre. The 8-bit sync word kills that, so only a
  correctly-aligned frame validates.
- **Why majority voting?** The payload is stamped many times across the page;
  voting per slot means a few mangled gaps don't change the answer.
- **Why "soft repair"?** If the CRC just barely fails, the decoder flips only the
  few least-confident bits and re-checks. With 16 check bits, the chance of this
  validating a wrong ID is negligible — which is why "wrong centre" stays at 0.

---

## Roadmap to Round 2

- **Real-photo validation:** print papers, photograph with actual phones, publish
  accuracy curves (the simulation pipeline mirrors this so the harness carries over).
- **Sub-150-dpi robustness:** homography rectification from detected line baselines;
  decode from a crumpled or half-visible page.
- **Per-invigilator fingerprints:** extend IDs from centres (16-bit) to individual
  paper bundles.
- **Agentic monitoring layer:** an agent watching escrow access logs that flags
  early-decrypt attempts and anomalous download patterns and auto-drafts incident
  reports with the traced evidence attached.
- **Web dashboard:** an upload-a-leak portal plus a distribution console for boards.

## License

MIT — see LICENSE.
