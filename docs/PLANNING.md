# RF Academy — planning kickoff

**Status:** decisions locked 2026-07-13 → see the authoritative spec: `2026-07-13-rf-academy-design.md`.
This doc is the original idea/decision-space capture (kept for context).

**Resolved:** audience = *adaptive, all three personas* (Certifying/Curious/Engineer selector) · MVP =
Spectrum & Channels + Path-loss/Coverage + dB/dBm/EIRP · stack = Next.js + React · deploy = Cloudflare Pages.

## The idea
An **interactive web app that teaches Wi-Fi / RF the way visual learners actually learn it** — by
*seeing and manipulating* the physics, not reading about it. Target: students and people studying for
wireless certifications (CWNP's CWNA/CWAP line, Ekahau/CWDP design, ham/RF fundamentals). Turn the
abstract, math-heavy parts of RF into things you can drag a slider on and watch change.

**Why it's needed:** RF is the classic "I passed the test but never *saw* it" subject. Existing study
material is slides + equations. Nobody has a good, free, interactive "explorable" for Wi-Fi RF the way
there are for, say, neural nets or signal processing. That's the white space.

## Who it's for (pick primary)
- **A. Cert candidates** — CWNA especially. Study aid mapped to exam objectives. Quiz/checkpoint mode.
- **B. Students / self-learners** — curiosity-driven, "explain it visually," less exam-shaped.
- **C. Working net engineers** — quick intuition-refreshers + shareable teaching tools for their teams.
(Not mutually exclusive, but the *primary* one sets tone: exam-aligned vs. exploratory.)

## Candidate interactive modules (the RF concepts → visualizations)
Each is a self-contained "explorable" — one screen, live controls, immediate visual feedback.

1. **Spectrum & channels** — 2.4 / 5 / 6 GHz band plans; drag channel width (20/40/80/160/320 MHz);
   watch overlap, co-/adjacent-channel interference, DFS & 6 GHz PSC channels light up. *(CWNA gold.)*
2. **Propagation & path loss** — free-space path loss vs. distance/frequency; walls/attenuation;
   Fresnel zone; a live coverage heatmap you can drop an AP into and move walls around.
3. **dB / dBm / mW** — the thing everyone fumbles. A converter + "10× rule" visualizer; EIRP =
   Tx power + antenna gain − cable loss, shown as a stacking bar.
4. **Modulation & MCS** — BPSK→QPSK→16/64/256/1024-QAM constellations; SNR slider degrades the
   constellation and drops you to a lower MCS/data rate. Ties SNR → rate viscerally.
5. **Antennas** — 2D/3D radiation patterns (omni vs. directional vs. patch); gain, beamwidth,
   polarization; drag the antenna and watch coverage change.
6. **OFDM / OFDMA** — subcarriers, guard intervals; OFDMA resource units (Wi-Fi 6) shown as a
   time-frequency grid you can allocate to clients.
7. **Airtime & CSMA/CA** — why one slow client hurts everyone; hidden-node / RTS-CTS animation.
8. **(stretch) Roaming & cell design** — overlapping cells, -67 dBm design target, roaming triggers.

MVP is probably **1–4** (the highest-value CWNA visual pain points); the rest are a roadmap.

## Approach options (to decide)
- **Framework:** (a) **Next.js + React** (matches the SpookyWrt landing stack — R3F available for the
  3D antenna/heatmap bits; easy to fold into the console later) · (b) **SvelteKit** (lighter, great for
  explorables, less ceremony) · (c) **Astro + islands** (content-first, ship mostly static, hydrate the
  interactive bits). Recommendation leans (a) for ecosystem reuse, unless we want max lightness.
- **Rendering:** Canvas 2D for spectrum/constellation/heatmap; WebGL/Three (R3F) only where 3D earns it
  (antenna patterns). D3 for the charty bits. Keep the physics in small pure TS modules (testable).
- **Hosting:** static export → Cloudflare Pages (matches your JPC/reactor pattern). No backend for MVP.
- **Brand:** its own identity, or SpookyJuice-family (slime/near-black)? It could be a standalone
  teaching brand *or* the "Learn" tab inside SpookyProbe/console. TBD.

## Open decisions (need your steer)
1. **Primary audience** — A (cert-aligned) vs. B (exploratory) vs. C (engineer tools)?
2. **MVP scope** — which 2–3 modules ship first? (my pick: Spectrum/Channels + Path-loss/Coverage + dB/EIRP)
3. **Exam alignment** — build it explicitly against CWNA objectives w/ quiz checkpoints, or keep it a
   pure "playground" and add quizzing later?
4. **Brand & home** — standalone project, or a module of the SpookyJuice/SpookyProbe ecosystem?
5. **Stack** — Next/React (reuse) vs. Svelte/Astro (lighter)?

## Not now (YAGNI)
User accounts, progress-saving, payments, mobile app, content CMS, multi-language. All later, if ever.
