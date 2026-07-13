# RF Academy — Design (MVP)

**Date:** 2026-07-13 · **Status:** design for approval → build
**Decisions locked:** audience = *adaptive (all three personas)* · MVP = Spectrum & Channels +
Path-loss/Coverage + dB/dBm/EIRP · stack = Next.js + React (static export → Cloudflare Pages).

## 1. Concept
An interactive web app that teaches Wi-Fi/RF by letting the learner **manipulate the physics and watch
it respond**. It **tailors itself to how the person learns** via a persona the user picks (and can
change any time) — the same content, reframed. No accounts, no backend; everything runs client-side.

## 2. The adaptive layer (persona system) — the differentiator
A single piece of app state, `persona`, chosen on first visit and switchable from the header. It is
**presentation-level adaptivity**, not ML — cheap, honest, and genuinely useful:

| Persona | Framing | Exam badges | Quizzes | Equations |
|---|---|---|---|---|
| **Certifying** (CWNA) | exam-precise language, "why the exam cares" | shown (CWNA objective tags) | checkpoint quiz per module | shown + named |
| **Curious** | plain-language, analogy-first | hidden | optional "test yourself" | collapsed by default |
| **Engineer** | terse, numbers-forward, real-world defaults | hidden | off | shown |

Each module reads `persona` and adjusts: copy blocks, whether the equation panel + objective badge +
quiz render, and default control values. One `PersonaContext` + a small `copy` map per module. Room to
grow later into progress-tracked *adaptive* sequencing — explicitly out of MVP scope.

## 3. The three MVP modules
Each module = one route, one `<Canvas2D>` visualization + a control panel + a persona-aware explainer.

### 3a. Spectrum & Channels  `/spectrum`
- **See:** the 2.4 / 5 / 6 GHz band laid out as a frequency axis with channels as blocks.
- **Do:** pick band; drag channel-width (20/40/80/160/320 MHz); select a channel; toggle a second AP to
  visualize **co-channel vs. adjacent-channel overlap**; toggle DFS + 6 GHz **PSC** highlighting.
- **Payoff:** *sees* why 2.4 GHz only has 1/6/11, why 80 MHz eats the band, what DFS/PSC mean.
- **Physics:** 2.4 GHz ch 1–13 at 2412+5·(n−1) MHz, 22 MHz wide; 5 GHz UNII bands + DFS ranges;
  6 GHz 20 MHz channels 1–233, PSC = every 16th (5,21,…,229). Overlap = spectral-mask intersection.

### 3b. Path-loss & Coverage  `/coverage`
- **See:** a top-down room; drop an AP; a live signal heatmap (green→amber→red by dBm).
- **Do:** set Tx power + frequency; drag the AP; drop walls (drywall/brick/glass) and watch shadows;
  read RSSI at the cursor; toggle the **-67 dBm design contour**.
- **Payoff:** intuition for FSPL, why 5/6 GHz covers less than 2.4, what walls cost you.
- **Physics:** FSPL(dB) = 20·log₁₀(d_km) + 20·log₁₀(f_MHz) + 32.44; RSSI = EIRP − FSPL − Σ wall losses.

### 3c. dB / dBm / mW / EIRP  `/decibels`
- **See:** a live converter + a stacked EIRP bar (Tx power + antenna gain − cable loss).
- **Do:** slide any value; watch the "10× = +10 dB, 2× = +3 dB" rule animate; build an EIRP budget.
- **Payoff:** kills the #1 RF confusion; connects directly into 3a/3b (EIRP feeds coverage).
- **Physics:** mW = 10^(dBm/10); dBm = 10·log₁₀(mW); EIRP(dBm) = Tx(dBm) + gain(dBi) − loss(dB).

## 4. Architecture
```
Next.js App Router (static export, basePath TBD)
  app/
    layout.tsx           → PersonaProvider + header (persona switch) + nav
    page.tsx             → home / module gallery
    spectrum|coverage|decibels/page.tsx
  src/
    rf/                  → PURE, framework-free physics (unit-tested): fspl.ts, decibels.ts,
                           channels.ts (band plans + overlap), walls.ts
    modules/             → one folder per module: <Module>.tsx + controls + copy.ts (persona text)
    ui/                  → Canvas2D wrapper, sliders, BandAxis, Heatmap, ExplainerPanel, QuizBlock
    persona/             → PersonaContext, persona types, usePersona()
    store/               → Zustand (persona + per-module control state, persisted to localStorage)
```
- **Rendering:** Canvas 2D for all three MVP modules (spectrum axis, heatmap, bars). WebGL/R3F deferred
  until the 3D antenna module. D3 only if a module needs real axes/scales.
- **Physics isolated in `src/rf/`** as pure functions → fully unit-testable, reusable, and portable
  (could later power the SpookyWrt console's "explain my Wi-Fi" narration).
- **State:** Zustand; persona persisted to localStorage so the app remembers how you learn.
- **Static export** → Cloudflare Pages (matches the JPC/reactor deploy pattern).

## 5. Testing
- `src/rf/*` gets Vitest unit tests: dB↔mW round-trips, FSPL against known values (e.g. 2.4 GHz @ 100 m),
  channel-overlap truth table (1/6/11 non-overlapping; 1+2 overlap), PSC channel set, EIRP budget.
- Component smoke tests for each module (renders, controls update state).
- Physics correctness is the thing that must be right — visual learners will trust the numbers.

## 6. Error handling / edges
- All inputs clamped to physical ranges (Tx 0–30 dBm, gain 0–24 dBi, distance > 0). No NaN reaches the
  canvas. Unsupported combos (e.g., 320 MHz on 2.4 GHz) are disabled in the UI, not errored.

## 7. Brand & home
Own lightweight identity for now (clean, "instrument-grade" — not the SpookyJuice hazard skin; this is a
teaching tool, calm and legible). Designed so it can later mount as a **"Learn" tab inside the
SpookyProbe/console**. Name "RF Academy" is a working title.

## 8. Roadmap (post-MVP)
QAM/MCS-vs-SNR · antenna patterns (R3F 3D) · OFDM/OFDMA grid · airtime/CSMA-CA · roaming/cell design ·
progress-tracked adaptive sequencing · per-module quiz banks aligned to full CWNA objectives.

## 9. Out of scope (YAGNI)
Accounts, cloud progress-sync, payments, native app, CMS, i18n, real ML adaptivity.
