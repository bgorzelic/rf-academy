# RF Academy

**A cert-prep learning platform for the people traditional prep keeps failing** — the test-anxious,
the distractible, the "it never sticks" learners. Not more content: a *delivery experience* that fuses
short animated video with an interactive webapp into one repeatable **learning loop**, adaptive to
*why* a given person struggles.

**Pilot subject:** Wi-Fi / RF (CWNP · CWNA). The method generalizes to any cert.

## The loop (the core IP)
Every concept runs the same five beats instead of "read chapter, take quiz":
**Watch** (animated, dual-coded) → **Do** (interactive explorable) → **Recall** (low-stakes retrieval)
→ **Lock in** (spaced repetition) → **Rehearse** (exam-sim with the anxiety engineered out).

## Status
Planning + a working MVP proof. **Live prototype:** the full loop for dB/dBm/EIRP (the universal RF
stumbling block), adaptive to anxiety / focus / retention profiles.
- `prototype/rf-loop.html` — self-contained working proof (open in a browser).
- `docs/2026-07-13-rf-academy-design.md` — the authoritative design.
- `docs/PLANNING.md` — original idea + decision capture.
- `docs/RESOURCES.md` — curated RF / Wi-Fi / certification starter shelf.

## Next
Scaffold the real app: **Next.js + React**, static export → Cloudflare Pages, physics isolated as a
pure/unit-tested `src/rf/` lib (FSPL, dB math, channel plans), Zustand for the adaptive persona state.
MVP modules: dB/dBm/EIRP · Spectrum & Channels · Path-loss/Coverage.

## Lineage
Split out of the SpookyWrt / LinkStar H68K session (2026-07-13). Sibling of SpookyWrt & SpookyProbe;
the loop may later mount as a "Learn" tab inside the SpookyJuice console.
