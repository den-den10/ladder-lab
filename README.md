# Ladder Lab — interactive ladder-logic teaching game

A single-page, offline-capable PLC ladder-logic simulator built for **Session 2 ("How machines think")** of an OT (Operational Technology) security course.

It shows a two-tank water station (pumps P-101 / P-102) on the left and a full interactive ladder editor on the right. Students build logic to meet a series of tasks of increasing complexity, then face a set of defensive red-team drills where the simulator plays the attacker.

## Contents

- **`ladder-lab.html`** (also served as `index.html`) — the student lab. Open it in any modern browser.
- **`ladder-lab-instructor.html`** — the instructor guide: session plan, task solutions, drill walkthroughs, and an OT-security control map (IEC 62443 / 61511, NIST SP 800-82).

## What's inside the lab

- Live process graphic (tanks, pumps, valves, level switches, transmitters, alarm/run lamps) and an operator panel.
- A real ladder editor: NO/NC contacts, coils, Set/Reset, on-delay timers (TON/TOF), counters (CTU) with RES, and Compare on analog values. Series = AND, parallel branch = OR.
- A scan-cycle PLC engine (read inputs → solve rungs top-to-bottom / left-to-right → write outputs), run / pause / single-scan / reset, and a per-task grader.
- Built-in tutorials (rows & branches, outputs as contacts, timers & memory, counters & RES, compare).
- **Defensive red-team drills (D1–D5):** the plant logic is **locked**; the simulator spoofs sensors/flags, and students add only *detection and trip* rungs to defend. No attack logic is authored by the student.
- Light / dark theme toggle, progress saved in `localStorage`.

## Running it

Just open `ladder-lab.html` (or `index.html`) in a browser — no build, no server. It works offline; the only external request is for Google Fonts, which falls back to system fonts cleanly.

### GitHub Pages

If Pages is enabled for this repo (Settings → Pages → deploy from `main` / root), the lab is served at the Pages URL via `index.html`.
