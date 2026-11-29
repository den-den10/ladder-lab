<h1 align="center">⚡ Ladder Lab</h1>

<p align="center"><b>Learn PLC ladder logic by actually running it.</b><br>
A two-tank water station, a real ladder editor, and a scan-cycle engine — all in one HTML file. No install. Works offline.</p>

<p align="center">
  <a href="https://den-den10.github.io/ladder-lab/"><b>▶ Live demo</b></a> ·
  <a href="https://den-den10.github.io/ladder-lab/ladder-lab-instructor.html">Instructor guide</a>
</p>

<p align="center">
  <img alt="single HTML file" src="https://img.shields.io/badge/build-none%20·%20one%20HTML%20file-16984a">
  <img alt="works offline" src="https://img.shields.io/badge/works-offline-2c7cc0">
  <img alt="license MIT" src="https://img.shields.io/badge/license-MIT-444">
</p>

---

Most people learn ladder logic from static diagrams and never see a rung *energize*. Ladder Lab fixes that. You wire contacts and coils on the right, and a live water station reacts on the left — pumps start, tanks fill, alarms trip — scan by scan, exactly like a real PLC.

It's built for **Session 2 of an OT (Operational Technology) security course**, but it works as a standalone intro to industrial control for anyone.

## Why it's the fastest way to *get* ladder logic

- **You see the power flow.** Rungs light up green as they conduct. "Series = AND, parallel = OR" stops being a slogan and becomes something you watch happen.
- **The plant is real enough to matter.** Two tanks, two pumps, a valve, level switches *and* analog transmitters, an E-stop, an alarm beacon. Your logic has consequences you can see.
- **A grader, not a lecture.** Each task checks your rungs against the actual plant behavior and tells you what's still wrong.
- **It teaches the whole toolbox:** NO/NC contacts, coils, Set/Reset latches, on-delay timers (TON/TOF), counters (CTU) with RES, and Compare on analog values.
- **One scan at a time.** Step the PLC a single scan to watch *read inputs → solve rungs top-to-bottom → write outputs* unfold. This is the mental model everything else is built on.

## 🛡️ The part that makes it stick: defensive red-team drills

After you can build logic, five drills (**D1–D5**) flip the room around. The **plant program is locked** and the **simulator becomes the attacker** — it spoofs a high-level switch, freezes a sensor, feeds a bogus transmitter reading, forces a hidden flag. A tank is overflowing and the HMI looks fine.

Your job is **defense only**: add detection and trip rungs that catch the lie — cross-check a switch against the analog transmitter, trip on a stuck sensor, fall back to independent instrumentation. You never write an attack; you learn to spot one and engineer it out.

> It's the cleanest hands-on way we've found to teach sensor spoofing, instrument independence, and fail-safe design — the ideas behind Stuxnet, TRITON, and the IEC 62443 / 61511 safety world — without teaching anyone how to break a plant.

## Try it in 30 seconds

**Online:** open the [live demo](https://den-den10.github.io/ladder-lab/).

**Offline / local:** download `ladder-lab.html` and double-click it. That's the whole install. No server, no build step, no dependencies (it pulls Google Fonts if online and falls back to system fonts if not). Your progress is saved in the browser.

## What's in the repo

| File | What it is |
|------|------------|
| [`ladder-lab.html`](ladder-lab.html) | The student lab (also served as `index.html`). |
| [`ladder-lab-instructor.html`](ladder-lab-instructor.html) | Instructor guide: 90-min session plan, task solutions, drill walkthroughs, and an OT-security control map (IEC 62443 / 61511, NIST SP 800-82). |

## Use it in your own class

It's one file — fork it, edit the tasks, change the plant, rebrand it. Light/dark theme included. If you teach with it or improve it, a star or a PR is very welcome.

## License

MIT — do whatever helps people learn. See [`LICENSE`](LICENSE).
