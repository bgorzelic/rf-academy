# RF Academy — comprehensive library

This is the seed shelf for building RF Academy into an actual learning system, not a certificate vending machine.

The point of this library:
- build real RF intuition
- tie protocol behavior to what happens on the air
- map back to cert objectives when useful
- give different learner lanes: beginner, cert-driven, working engineer, deep technical

Notes:
- where a title has many editions, prefer the newest edition that matches the current exam or standards era
- CWNP cert pages and self-study pages are the official scope anchors; books are the deeper substrate
- this list mixes official cert guides, engineering texts, protocol references, and practical lab books on purpose

## Official certification anchors

### CWNP / Wi-Fi
Use these to keep RF Academy aligned to real Wi-Fi objectives and current exam scope.

- CWNP Self Study
  - https://www.cwnp.com/it-certification-self-study
- CWNP Resources Hub
  - https://www.cwnp.com/it-certification-training-resources
- CWNP Certification Exams
  - https://www.cwnp.com/certifications/exams
- CWAP course outline
  - https://www.cwnp.com/training/instructorled/cwap-course-outline
- CWSP course outline
  - https://www.cwnp.com/training/instructorled/cwsp-course-outline
- CWDP course outline
  - https://www.cwnp.com/training/instructorled/cwdp-course-outline

### Cisco
Cisco cert books matter because a lot of learners do not live in pure RF world; they live in enterprise WLANs attached to routing, switching, controllers, NAC, and campus architecture.

### CompTIA
CompTIA is the on-ramp for learners starting from zero or pivoting into networking.

## 1) CWNP / vendor-neutral Wi-Fi shelf

These are the cleanest match for RF Academy’s first wave of content.

- CWNA: Certified Wireless Network Administrator Official Study Guide
  - David D. Coleman, David A. Westcott
  - Best use: fundamentals, exam alignment, core Wi-Fi mental models
- CWNA Certified Wireless Network Administrator Official Deluxe Study Guide
  - David D. Coleman
  - Best use: broader prep pack for beginners who want more scaffolding
- CWDP Certified Wireless Design Professional Official Study Guide
  - Shawn M. Jackman
  - Best use: channel plans, coverage, roaming, design constraints, architecture
- CWAP Certified Wireless Analysis Professional Official Study Guide
  - David A. Westcott, David D. Coleman, Ben Miller
  - Best use: frame analysis, captures, troubleshooting, protocol truth
- CWSP Certified Wireless Security Professional Official Study Guide
  - David D. Coleman, David A. Westcott, Bryan E. Harkins
  - Best use: 802.1X, EAP, WLAN security, attack/defense concepts

## 2) Wi-Fi protocol and WLAN deep-dive shelf

These are the books that help the product explain why Wi-Fi behaves the way it does.

- 802.11 Wireless Networks: The Definitive Guide
  - Matthew Gast
  - Best use: protocol behavior, MAC fundamentals, frame-level intuition
- 802.11 Wireless LAN Fundamentals
  - Pejman Roshan
  - Best use: older but strong fundamentals and framing for WLAN newcomers
- Next Generation Wireless LANs
  - Eldad Perahia, Robert Stacey
  - Best use: PHY/MAC evolution, 802.11n/802.11ac concepts, higher-end technical grounding
- Wireless Networking in the Developing World
  - Rob Flickenger, Corinna "Elektra" Aichele, Carlo Fonda, et al.
  - Best use: practical wireless deployment thinking, link budgets, field-minded intuition

## 3) RF / antennas / propagation / electronics shelf

This is the physical truth layer behind the interactive modules.

- Microwave Engineering
  - David M. Pozar
  - Best use: transmission lines, matching, microwave networks, serious RF theory
- Antenna Theory: Analysis and Design
  - Constantine A. Balanis
  - Best use: gain, beamwidth, lobes, polarization, radiation patterns
- RF Circuit Design
  - Christopher Bowick
  - Best use: approachable RF design and matching-network intuition
- RF Microelectronics
  - Behzad Razavi
  - Best use: transceiver internals, signal chains, deeper hardware understanding
- Introduction to RF Propagation
  - John S. Seybold
  - Best use: path loss, fading, coverage, environmental effects
- Practical RF Handbook
  - Ian Hickman
  - Best use: hands-on bridge from formulas to real bench intuition
- Practical Antenna Handbook
  - Joseph J. Carr; newer editions also include George W. Hippisley and Karl F. Warnick
  - Best use: making antenna ideas practical enough to teach clearly

## 4) Amateur radio / hands-on RF shelf

Ham material is underrated for teaching. It tends to explain RF like a craft instead of a gatekept theory stack.

- The ARRL Antenna Book
  - ARRL
  - Best use: practical antennas, feed lines, SWR, real-world tradeoffs
- The ARRL Handbook for Radio Communications
  - ARRL / H. Ward Silver in some editions
  - Best use: broad practical electronics + RF reference shelf
- ARRL Ham Radio License Manual
  - ARRL
  - Best use: beginner-friendly entry into RF language and radio operating concepts

## 5) Cisco and enterprise networking shelf

RF Academy should not stop at “radio waves exist.” A real Wi-Fi engineer must understand the network the WLAN plugs into.

### Core Cisco cert shelf
- CCNA 200-301 Official Cert Guide, Volume 1
  - Wendell Odom
  - Best use: routing/switching/network basics that Wi-Fi engineers still need
- CCNA 200-301 Official Cert Guide, Volume 2
  - Wendell Odom
  - Best use: deeper CCNA scope, ops thinking, enterprise context
- CCNA 200-301 Official Cert Guide Library
  - Wendell Odom
  - Best use: full CCNA path in one purchase
- 31 Days Before Your CCNA Exam
  - Allan Johnson
  - Best use: review/rehearsal cadence and exam warm-up

### Enterprise / design / routing shelf
- CCNP and CCIE Enterprise Core ENCOR 350-401 Official Cert Guide
  - Brad Edgeworth, Jason Gooley, David Hucaby
  - Best use: serious enterprise architecture, services, operations, routing/switching depth
- CCNP Enterprise Advanced Routing ENARSI 300-410 Official Cert Guide
  - Raymond Lacoste, Bradley Edgeworth
  - Best use: advanced routing, troubleshooting, path selection, operational depth
- CCNP Enterprise Wireless Design ENWLSD 300-425 and Implementation ENWLSI 300-430 Official Cert Guide
  - Jerome Henry
  - Best use: modern Cisco enterprise wireless architecture and implementation
- Troubleshooting Campus Networks
  - Priscilla Oppenheimer, Joseph Bardwell
  - Best use: troubleshooting method, campus thinking, failure isolation
- Implementing Cisco IP Routing (ROUTE) Foundation Learning Guide
  - Diane Teare; later editions with Bob Vachon and Rick Graziani
  - Best use: routing depth for wireless engineers who need stronger network backbone knowledge
- Designing Cisco Network Service Architectures (ARCH) Foundation Learning Guide
  - John Tiso
  - Best use: design mindset and enterprise architecture
- CCDA 640-864 Official Cert Guide
  - Anthony Bruno, Steve Jordan
  - Best use: structured network design thinking
- Cisco LAN Switching Configuration Handbook
  - Stephen McQuerry, David Jansen, David Hucaby
  - Best use: switching depth, campus behavior, operational CLI grounding

## 6) Networking fundamentals beyond the cert silo

These are the books that stop someone from becoming a quiz robot.

- Computer Networks
  - Andrew S. Tanenbaum, David J. Wetherall
  - Best use: broad networking theory and mental models
- TCP/IP Illustrated, Volume 1
  - W. Richard Stevens, later editions with Kevin Fall
  - Best use: protocol mechanics, packet behavior, serious networking maturity
- Routing TCP/IP, Volume I
  - Jeff Doyle, Jennifer Carroll
  - Best use: practical routing foundations
- Routing TCP/IP, Volume II
  - Jeff Doyle
  - Best use: advanced routing depth
- Interconnections
  - Radia Perlman
  - Best use: bridges, switches, routing, why networks are designed the way they are
- Network Warrior
  - Gary A. Donahue
  - Best use: operator-style practical networking, implementation mindset

## 7) CompTIA on-ramp shelf

Good for learners who are not ready to jump straight into CWNA or CCNA.

- CompTIA Network+ Certification All-in-One Exam Guide
  - Mike Meyers
  - Best use: friendly networking on-ramp, broad foundational coverage
- CompTIA Security+ Get Certified Get Ahead
  - Darril Gibson
  - Best use: practical security baseline before deeper wireless security
- Mike Meyers' CompTIA Security+ Certification Guide
  - Mike Meyers, Bobby E. Rogers; later editions with Scott Jernigan
  - Best use: security fundamentals in accessible language
- CompTIA Security+ Study Guide
  - Mike Chapple, David Seidl
  - Best use: cleaner security reference / alternative teaching style

## 8) Wireless security / attack / defense shelf

This matters for advanced WLAN learners and for making RF Academy credible beyond the basics.

- Hacking Exposed Wireless
  - Johnny Cache, Vincent Liu; later editions with Joshua Wright
  - Best use: attack surface, offensive thinking, defensive motivation
- Kali Linux Wireless Penetration Testing Beginner's Guide
  - Cameron Buchanan, Vivek Ramachandran; later editions vary
  - Best use: practical tooling, labs, rogue AP / capture / cracking workflows

## 9) How to turn this shelf into RF Academy lanes

### Lane A — absolute beginner / anxious learner
Goal: remove fear, build intuition, delay heavy math until it has a picture.

Order:
1. ARRL Ham Radio License Manual
2. CompTIA Network+ All-in-One
3. CWNA Official Study Guide
4. RF Academy visual modules on dB, channels, coverage

### Lane B — cert-driven Wi-Fi learner
Goal: pass CWNA while actually understanding the material.

Order:
1. CWNA Official Study Guide
2. 802.11 Wireless Networks: The Definitive Guide
3. CWDP or CWAP depending on goal
4. RF Academy quizzes mapped to objectives
5. Exam simulation only after concept mastery

### Lane C — working network engineer crossing into wireless
Goal: connect RF behavior to enterprise networking reality.

Order:
1. CCNA Vol 1 + Vol 2
2. CWNA
3. ENCOR
4. ENWLSD / ENWLSI
5. Troubleshooting Campus Networks
6. RF Academy coverage + airtime + roaming modules

### Lane D — deep technical / engineer persona
Goal: build the layer below the certs.

Order:
1. Pozar
2. Balanis
3. Seybold
4. Razavi
5. Gast / Perahia
6. RF Academy advanced explainers, calculations, and labs

## 10) Product implication: what RF Academy should actually teach

The library points to a curriculum architecture:

- RF intuition layer
  - dB/dBm/mW/EIRP
  - propagation and attenuation
  - channelization and spectral overlap
  - antenna behavior and polarization
- protocol layer
  - association/authentication
  - frame types and airtime
  - modulation, MCS, OFDM/OFDMA
  - roaming behavior
- enterprise layer
  - switching and VLANs
  - routing and services
  - controllers, CAPWAP, policy, auth
  - design and troubleshooting workflows
- security layer
  - WPA2/WPA3
  - 802.1X and EAP
  - common attack paths
  - hardening and monitoring
- lab layer
  - packet capture interpretation
  - coverage planning
  - link-budget exercises
  - failure injection and troubleshooting drills

That is the difference between “here’s your cert” and “you can actually reason about wireless systems.”

## 11) Next acquisitions / next research pass

Still worth adding in the next pass:
- exact current ISBNs for the latest CWNA/CWAP/CWDP/CWSP editions
- stronger Wi-Fi 6 / Wi-Fi 7 modern texts if the newer titles can be verified cleanly
- Ekahau / survey-specific books and lab manuals
- SDR / spectrum-analysis books and practical labs
- high-signal video courses, capture labs, and public pcap repositories
