# RF Academy — HANDOFF

> Last session: 2026-07-13. Split out of the SpookyWrt/H68K session into its own repo.

## What it is
A cert-prep **learning platform for the people traditional prep keeps failing** (test-anxious,
ADHD/dyslexia, low-retention). Fuses short animated video + interactive webapp into one **5-beat learning
loop** (watch → do → recall → space → simulate), adaptive to *why* the learner struggles. **CWNA/Wi-Fi is
the pilot**; the method generalizes to any cert. Teach understanding, not just certificates.

## State
- **Working MVP proof shipped** — the full loop for **dB/dBm/EIRP**, live + adaptive.
  Artifact: https://claude.ai/code/artifact/1f3f945e-6221-4baa-8153-62bc757c2378
  Source: `prototype/rf-loop.html`
- Design locked, decisions made, book/curriculum research compiled (CWNP/Cisco/CompTIA/RF).
- **No Next.js app scaffolded yet.**

## Next steps
1. Scaffold the Next.js app (App Router, static export → Cloudflare Pages) with a pure, unit-tested
   `src/rf/` physics lib first.
2. Port the dB/dBm/EIRP loop into the app as module #1.
3. Build Spectrum & Channels + Path-loss/Coverage modules.
4. Verify flagged ISBNs/editions before publishing any curriculum.

## Open questions
- Brand identity + final name (working title "RF Academy").
- Video: keep code-animated, or add real/AI video later.
- Free-tier vs paid; when (if ever) a backend is needed for progress-sync.

## Read this first
**`docs/HANDOFF-BRIEF.md`** — the complete self-contained brief: mission, the loop, adaptive system, MVP,
architecture, and the full curriculum/source research with accuracy flags. (Also formatted for feeding to
Hermes CLI.) See also `docs/2026-07-13-rf-academy-design.md` and `docs/PLANNING.md`.
