# RF Academy — Complete Project Brief & Handoff

**For:** Hermes CLI (or any agent continuing this project standalone).
**Compiled:** 2026-07-13. Self-contained — you do not need the originating conversation.
**Repo:** `~/dev/projects/rf-academy` (own git repo, split out of the SpookyWrt/H68K session).

---

## 1. What it is — the mission

**A cert-prep learning platform for the people traditional prep keeps failing.** Not more content — a
*delivery experience* engineered for learners the standard model leaves behind: the **test-anxious** (know
it, freeze in the room), those who **learn differently** (ADHD/dyslexia — reading-heavy study encodes
nothing), and the **low-retention** ("I get it, then it's gone"). The bet: these people fail not because
they can't do the work, but because the *delivery* doesn't fit their brain. They've often paid $200–500 a
sitting and failed 2–3×, so they're a high-pain, high-willingness-to-pay, poorly-served market.

**The philosophy:** teach real understanding, not just hand out certificates. Fuse **short video +
interactive webapp** into one repeatable learning loop. **CWNA / Wi-Fi is the pilot subject** (leverages
domain expertise + interactive RF visualizations); the method generalizes to any cert afterward.

**Documentation-first ethos:** every feature ships with docs; every screen answers "what am I looking at
/ how do I do this"; onboarding is guided and plain-language, never a dumb form.

---

## 2. Decisions locked (with a real human in the loop)

| Decision | Choice |
|---|---|
| Primary audience | **All three struggle-types**, adaptive to which one the learner has |
| First market | **CWNA / Wi-Fi RF** as the pilot (method generalizes later) |
| MVP modules | **dB/dBm/EIRP**, **Spectrum & Channels**, **Path-loss/Coverage** |
| Video for MVP | **Code-generated animated explainer** (no filming) |
| Stack | **Next.js + React**, static export → **Cloudflare Pages** |
| Physics | Isolated as a **pure, unit-tested TS lib** (`src/rf/`) |
| State | **Zustand**, persona persisted to localStorage |
| Brand | Own calm, "instrument-grade" identity (NOT the SpookyJuice hazard skin — this is a teaching tool) |

Explicitly out of scope (YAGNI): accounts, cloud progress-sync, payments, native app, CMS, i18n, real ML
adaptivity.

---

## 3. The core IP — the learning loop

Every concept runs the same **five beats** instead of "read chapter, take quiz." Each beat maps to proven
learning science, which is *why* it works for strugglers:

1. **Watch** — a 2–4 min animated, dual-coded explainer (you *see* the idea, don't read it). → beats
   "wall of text encodes nothing."
2. **Do** — an interactive explorable: drag it, break it, feel it. → dual-coding + engagement for ADHD.
3. **Recall** — an immediate low-stakes check, framed "let's see what stuck," never punitive. → retrieval
   practice, the single most proven retention lever.
4. **Space** — a scheduler resurfaces fading concepts at widening intervals. → spaced repetition; it
   *sticks* instead of cram-then-gone.
5. **Simulate** — an exam-room mode that ramps realism gradually, pacing + reframing baked in. → anxiety
   desensitization, so the real test isn't a cliff.

Progress is shown as **mastery + readiness + confidence**, never a bare failing score. The anti-anxiety
framing IS the product.

---

## 4. The adaptive layer (the differentiator)

Onboarding asks *what trips you up* (freeze / can't focus / doesn't stick — pick any). That persona tunes
the loop (presentation-level adaptivity, one bit of persisted state — honest and cheap, not ML):

- **Anxiety** → more low-stakes reps, earlier + gentler exam-sim, breathing/reframing cues, no red X's.
- **Focus (ADHD)** → shorter sessions, more Do-vs-Watch, tighter chunks, momentum streaks.
- **Retention** → aggressive spaced repetition, more Recall beats, active-recall prompts.

Most people are a blend — weight, don't bucket. Clear growth path to real progress-tracked sequencing later.

---

## 5. MVP — the working proof (already built)

**A live, self-contained prototype of the full five-beat loop for dB/dBm/EIRP** (the universal RF
stumbling block), adaptive to the anxiety/focus/retention personas, with anti-anxiety design (no red X's,
confidence framing, breathing pre-roll on the exam sim).

- **Live artifact:** https://claude.ai/code/artifact/1f3f945e-6221-4baa-8153-62bc757c2378
- **Source:** `prototype/rf-loop.html` (self-contained HTML/CSS/JS, Canvas animated explainer).
- **Flow:** welcome → onboarding (struggle-type) → Watch (animated: mW↔dBm ruler, +3 dB doubling bars,
  EIRP stack) → Do (drag Tx/gain/loss, live EIRP + mW) → Recall (low-stakes) → Space (spaced-rep
  timeline) → Simulate (calm exam-style EIRP question) → readiness dashboard.

**The physics (must stay correct — visual learners trust the numbers):**
- `mW = 10^(dBm/10)` ; `dBm = 10·log₁₀(mW)`
- `+10 dB = 10× power` ; `+3 dB = 2× power`
- `EIRP(dBm) = Tx power(dBm) + antenna gain(dBi) − cable loss(dB)`
- Path loss (for the Coverage module): `FSPL(dB) = 20·log₁₀(d_km) + 20·log₁₀(f_MHz) + 32.44` ;
  `RSSI = EIRP − FSPL − Σ wall losses`
- Channels (for Spectrum module): 2.4 GHz ch1–13 = 2412 + 5·(n−1) MHz, 22 MHz wide → non-overlapping
  1/6/11; 5 GHz = 5000 + 5·ch; 6 GHz = 5950 + 5·ch, PSC = every 16th channel (5,21,…,229).

---

## 6. Tech architecture (target for the real app)

```
Next.js App Router (static export → Cloudflare Pages)
  app/
    layout.tsx           → PersonaProvider + header (persona switch) + nav
    page.tsx             → module gallery
    (db|spectrum|coverage)/page.tsx
  src/
    rf/                  → PURE, framework-free physics (unit-tested): fspl.ts, decibels.ts,
                           channels.ts, walls.ts     ← the correctness core
    modules/             → one folder per concept: <Module>.tsx + controls + copy.ts (persona text)
    ui/                  → Canvas2D wrapper, sliders, BandAxis, Heatmap, ExplainerPanel, QuizBlock,
                           SpacedTimeline, ExamSim
    persona/             → PersonaContext, usePersona()
    store/               → Zustand (persona + per-module control state → localStorage)
```
- Canvas 2D for MVP modules (spectrum arcs, EIRP bars, coverage heatmap). WebGL/R3F only later (3D antenna).
- Vitest for `src/rf/` (dB round-trips, FSPL vs known values, channel-overlap truth table, EIRP budget).
- Each "video" beat is a **code-driven animated explainer** (Canvas timeline + synced captions), not a file.

---

## 7. Curriculum & source research — THE REFERENCES

Compiled by research agents 2026-07-13. **Accuracy caveats preserved** — do NOT treat unverified
editions/ISBNs as final; re-check flagged items against publisher/WorldCat before printing in curriculum.

### 7a. CWNP track (the vendor-neutral Wi-Fi/RF cert authority — CORE of the pilot)

**Structural fact:** Sybex stopped the *Official Study Guide* line after **CWNA-108 (2021)** / **CWSP-205
(2016)**. Current exam versions now use **CWNP's own self-published "Official Study and Reference Guide."**
Do not point students at an old Sybex edition for a *current* exam.

Verified current exam codes (July 2026): **CWT-100, CWS-100, CWNA-109, CWSP-208** (released Dec 2025),
**CWAP-405** (Apr 2025), **CWDP-305** (2024), **CWISA-103** (Nov 2025), **CWNE** = portfolio, no exam.

- **CWNA-109 Official Study & Reference Guide** — CWNP self-published — ISBN **978-1-7372166-8-1** *(verified)*.
  The anchor credential. Covers RF fundamentals, antennas, 802.11 PHY/MAC, OFDM/OFDMA, 6 GHz, Wi-Fi 6/6E
  + Wi-Fi 7 intro, security, site-survey basics.
- **CWNA Study Guide CWNA-108 (6th ed.)** — **David D. Coleman & David A. Westcott** — Sybex, 2021 — ISBN
  **9781119734505** *(verified)*. **Best-written, most complete CWNA teaching text**; ~90% timeless. Use as
  the teaching narrative + the CWNA-109 official guide for the deltas (6 GHz, Wi-Fi 7). Prior: CWNA-107
  (5th, 2018, **9781119425786**), CWNA-106 (4th, 2014).
- **CWTS/CWS/CWT Complete Study Guide** — **Robert J. Bartz** — Sybex, 2020 — ISBN **9781119385035**
  *(verified)*. The only trade book for the technician/specialist tiers.
- **CWSP Official Study Guide CWSP-205** — Coleman, Westcott, Harkins (+Jackman) — Sybex, 2016 *[verify
  authors/ISBN]*. Great on 802.1X/EAP + 802.11i; **outdated on WPA3/OWE/6 GHz** → pair w/ CWSP-208 guide.
- **CWAP Official Study Guide CWAP-402** — Westcott, Coleman, Mackenzie, Miller — Sybex, 2011 *[verify]*.
  Deep frame/spectrum analysis; predates ax → pair w/ CWAP-405 guide for HE/EHT/OFDMA captures.
- **CWDP Official Study Guide CWDP-302** — Westcott, Coleman, et al. — Sybex, 2011 *[verify]*. Design
  methodology durable; capacity math moved on → pair w/ CWDP-305 + Ekahau docs.
- Current CWSP-208 / CWAP-405 / CWDP-305 / CWISA-103 = **CWNP self-published guides** *[verify authors/ISBN
  on each product page]*.

### 7b. Cisco (wireless emphasis)

**Structural fact:** in **March 2026 Cisco split wireless into a dedicated cert track** — wireless was
**removed from CCNP Enterprise / ENCOR**; concentration exams renamed (**ENWLSD 300-425 → 300-110 WLSD**,
**ENWLSI 300-430 → 300-120 WLSI**), new core **WLCOR 350-101** *(third-party-reported code — verify on
cisco.com)*, CCIE Wireless practical → v1.1 (adds Meraki, Wi-Fi 6/7). **No confirmed Cisco Press guides
carry the new WLCOR/WLSD/WLSI titles yet** — treat exam-code alignment as transitional.

- **CCNA 200-301 Official Cert Guide, Volume 1** — **Wendell Odom** — Cisco Press, 2nd ed. 2024 — ISBN
  **9780138229634**. **Vol 1 holds the WLAN fundamentals** (RF basics, 802.11, AP modes, WLC/CAPWAP split-
  MAC, WLAN config, WPA2/WPA3/802.1X). Fundamentals depth — the on-ramp.
- **CCNP Enterprise Wireless Design ENWLSD 300-425 & Implementation ENWLSI 300-430 OCG** — **Jerome Henry &
  David Hucaby** (1st ed. also Robert Barton) — Cisco Press, 2nd ed. 2024 — ISBN **9780138249892**. **The
  pro-level Cisco wireless backbone** (site surveys, RF/RRM, mesh, roaming, HA; FlexConnect, QoS, location,
  secure connectivity; Wi-Fi 6 appendix). Now maps to renamed 300-110/300-120.
- **CCNP/CCIE Enterprise Core ENCOR 350-401 OCG** — Edgeworth, Garza Rios, Gooley, Hucaby — Cisco Press,
  2nd ed. 2023 *[confirm ISBN]*. Historically held the wireless-fundamentals chapters **removed from ENCOR
  in Mar 2026** → still a good reference for that WLCOR-era material.
- **Designing & Deploying 802.11 Wireless Networks** — **Jim Geier** — Cisco Press, 2nd ed. 2015 (ISBN
  9781587144301). Vendor-neutral design lifecycle; **pre-Wi-Fi 6** → methodology only.
- No dedicated CCIE Wireless OCG; Meraki/Catalyst-9800 → use **Cisco official docs**, not a trade book.
- **CWNA (Coleman & Westcott)** flagged again as the RF-theory foundation even Cisco engineers lean on.

### 7c. CompTIA + RF/antenna fundamentals + teaching texts

**Exam-code currency:** CompTIA A+ = **220-1201/220-1202 (V15, since Mar 2025)**; 220-1101/1102 retired
Sep 2025. Network+ current = **N10-009**.

- **CompTIA Network+ Study Guide N10-009** — **Todd Lammle & Jon Buhagiar** — Sybex, 6th ed., May 2024 —
  ISBN **9781394235605** *(verified)*. (This IS "the Todd Lammle book.") ~1 wireless chapter + RF basics:
  802.11a/b/g/n/ac/ax, 2.4/5/6 GHz, channels/width, antennas, WPA2/WPA3/802.1X. Intro depth.
- **CompTIA Network+ All-in-One (N10-009)** — **Mike Meyers** — McGraw-Hill *[confirm ed.]*. Heavily
  diagram/analogy-driven → **strong for visual/struggling learners** (directly relevant to the mission).
- **A+ (220-1201/1202)** — Meyers All-in-One (McGraw-Hill) and Docter & Buhagiar Complete Study Guide
  (Sybex), 2025 *[verify V15 ISBNs]*. Lighter wireless: standards, bands, SOHO router setup, BT/NFC/RFID.
- **RF/antenna fundamentals:** *Antenna Theory: Analysis and Design* — **Balanis**, Wiley 4th 2016 (grad-
  level, reference); *Practical Antenna Handbook* — **Carr & Hippisley**, 5th 2011 (math-light, hands-on);
  *The ARRL Antenna Book* (~25th ed.) + ***The ARRL Handbook*, 101st ed. 2024** *(verified)* = best single-
  volume RF grounding; *Antennas and Propagation for Wireless Comm Systems* — **Saunders & Aragón-Zavala**,
  Wiley 2nd 2007 (best for **link budgets / path loss / dB math**); *Microwave Engineering* — **Pozar**
  (advanced); *Principles of Electronic Communication Systems* — **Frenzel** (good teaching survey).
- **Vendor-neutral Wi-Fi canon:** the **Matthew S. Gast** trilogy (O'Reilly) — *802.11 Wireless Networks:
  The Definitive Guide* (2nd, 2005; MAC/framing bible, stops at g/i), *802.11n: A Survival Guide* (2012;
  best MIMO explainer), *802.11ac: A Survival Guide* (2013). **Gap: no canonical trade book for Wi-Fi
  6/6E (ax) or Wi-Fi 7 (be)** → lean on CWNA-109/CWAP-405 + vendor whitepapers (Aruba/HPE, Cisco, Extreme,
  Ekahau/Hamina).
- **For visual/struggling learners specifically:** Meyers All-in-One series; *Head First Networking*
  (O'Reilly, 2009 — puzzle/visual pedagogy); *Networking All-in-One For Dummies* (Doug Lowe); *Grob's Basic
  Electronics* (Schultz) if pre-RF electrical grounding is needed.
- **Security foundation:** *Real 802.11 Security: WPA and 802.11i* — **Edney & Arbaugh**, Addison-Wesley
  2003 (dated, no WPA3, but unmatched on *why* the architecture exists).

### 7d. Free / open resources (great for a free-tier or on-ramp)

- **cwnp.com** — free **exam-objectives PDFs** for every current exam (define exactly what's tested) +
  whitepapers/blog. **Single most important free artifact.**
- **Professor Messer** (professormesser.com) — free full CompTIA A+/Network+/Security+ video courses.
- **Ham-radio licensing** as an RF on-ramp: ARRL Technician/General manuals; public-domain question pools;
  free practice at **hamstudy.org**. Cheap, hands-on RF gateway before Wi-Fi-specific study.
- **RF Café** (rfcafe.com) — free dB/link-budget/path-loss references. **MIT OpenCourseWare** —
  electromagnetics/antennas (verify course numbers).
- **Practitioner blogs (vendor-neutral):** Devin Akin (Divergent Dynamics), mrn-cciew (Rasika
  Nayanajith), Revolution Wi-Fi (Andrew von Nagy), SemFio (François Vergès).
- **WLAN Pi** (wlanpi.com) — open-source survey/capture/analysis toolkit + community.
- **WLPC / Wireless LAN Professionals** (Keith Parsons) — hundreds of free deep-dive conference talks on
  YouTube. One of the richest free wireless libraries.
- **Ekahau ECSE / Hamina** — the practical site-survey course track (hands-on, alongside CWDP theory).

### 7e. Recommended curriculum spine (my synthesis)

1. **On-ramp / confidence:** ham Technician material or Professor Messer Network+ wireless → RF exists, is
   friendly, is visual.
2. **RF & Wi-Fi foundation (the heart):** **Coleman & Westcott CWNA** (teaching narrative) + **CWNA-109
   official** (current deltas). This is where dB/EIRP, antennas, Fresnel, OFDM/OFDMA, 6 GHz live — and it
   maps 1:1 to the RF Academy modules.
3. **Protocol depth:** Gast trilogy for MAC/framing/MIMO/VHT intuition.
4. **Vendor/pro paths (optional branches):** Cisco (Odom CCNA Vol 1 → Henry/Hucaby ENWLSD/ENWLSI) or the
   CWNP professional tier (CWSP/CWAP/CWDP).
5. **Hands-on:** WLAN Pi + Ekahau/Hamina surveying.

Map each RF Academy interactive module to its CWNA chapter so every explorable has an authoritative source.

---

## 8. Repo layout

```
~/dev/projects/rf-academy/
  README.md
  docs/
    PLANNING.md                       ← original idea + decision capture
    2026-07-13-rf-academy-design.md   ← authoritative MVP design
    HANDOFF-BRIEF.md                  ← this file
  prototype/
    rf-loop.html                      ← working MVP proof (dB/dBm/EIRP loop)
```
Git: initialized, design + prototype committed. No Next.js app scaffolded yet.

---

## 9. Next steps / open items

1. **Scaffold the Next.js app** per §6 (App Router, static export, `src/rf/` physics lib first + tests).
2. Port the prototype's dB/dBm/EIRP loop into the app as the first real module.
3. Build **Spectrum & Channels** and **Path-loss/Coverage** modules (physics in §5).
4. Verify the flagged ISBNs/editions in §7 before publishing any curriculum.
5. Decide brand identity + name (working title "RF Academy").
6. Later: video production decision (keep code-animated, or add real/AI video), spaced-repetition
   persistence (needs a backend or localStorage-only for MVP), free-tier vs paid.

---

## 10. My thoughts / recommendations (candid)

- **The wedge is the underserved learner, not the content.** Boson/Kaplan/Messer already cover the content.
  The defensible, differentiated thing is the *adaptive, anxiety-first delivery*. Protect that in every
  decision — the moment it becomes "another question bank," it's dead.
- **Ship the vertical slice, not breadth.** One concept through the *whole* loop that demonstrably feels
  different beats ten half-built modules. The dB prototype is that slice — get real strugglers to try it
  before building more.
- **CWNA is the right pilot** — small market but you have the domain, the RF is intensely visual (ideal for
  the method), and Coleman & Westcott give you an authoritative content spine that maps cleanly to modules.
  But the *bigger* money for the "failed 3× / desperate" audience is high-volume certs (CompTIA Security+/
  Network+, NCLEX). Prove the method on CWNA, then aim the engine at a high-volume market.
- **Keep the physics in a pure lib.** It's the trust layer; it's testable; and it can later power other
  things (e.g., a router console that "explains your Wi-Fi").
- **Watch the Wi-Fi 6E/7 content gap** (§7c) — there's no canonical trade book, so that content is a real
  authoring opportunity, not just a summarization job.
- **Beware scope creep into a general LMS.** Accounts, payments, CMS, mobile app — all YAGNI until the loop
  is proven to convert a struggler.
