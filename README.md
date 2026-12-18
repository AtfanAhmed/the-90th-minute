# The 90th Minute: Motor Learning in Soccer

*This was built during the term as a course project and uploaded to GitHub at the end of the term, so the history here starts with a single upload.*

An interactive web page that teaches motor-learning theory through soccer coaching. You're the coach. Your striker has a problem in the last minute of a match. You make four practice-design decisions, then watch an animated pitch play out what your choices would build.

**▶ Try it here: https://atfanahmed.github.io/the-90th-minute/**

Made for my PESS 201 "Impress Me" project at Concordia University of Edmonton (Fall 2026).

![The 90th Minute start screen](screenshots/hero.png)

## How it works

1. **Get a situation.** You get one of 15 late-game striker problems, like a first touch that keeps going into the defender, or runs that arrive too early for a cutback.
2. **Make four decisions.** Each one has three options, shuffled every time:
   - **READ:** name the real learning problem
   - **AIM:** choose the one cue you give the striker
   - **CHANGE:** redesign the practice
   - **TEST:** check whether the skill transfers to a new setup
3. **Read the feedback.** Every option is rated *Strong*, *Partly useful* or *Limits learning*. The feedback explains which constraint it changes and whether it supports adaptation and transfer. You can read your pick, step through the options one at a time, or compare all three.
4. **Watch the live pitch.** An animated pitch plays three attempts (**Baseline**, **Adaptation** and **Transfer**). The outcome of each one depends on the choices you made.
5. **Get your report.** You get a practice-design score out of 12 and a review of each decision next to the strongest option.

![Making a decision](screenshots/decision.png)

![The live pitch](screenshots/live-pitch.png)

![The practice-design report](screenshots/report.png)

## Motor-learning ideas covered

Newell's constraints model · constraints-led practice · perception-action coupling · variable practice · stages of learning (Fitts & Posner) · feedback (knowledge of results and performance, the guidance hypothesis) · the OPTIMAL theory (autonomy, expectancies, external focus) · transfer · retention

Each idea is explained in plain language on the page, along with where it shows up in the game. Full references are at the bottom of the page.

## Built with

- **One self-contained HTML file** using HTML, CSS and plain JavaScript, with no libraries or frameworks
- **SVG pitch animation:** the players, ball, passes and pressure zones are drawn and animated in SVG with `requestAnimationFrame`, and the animation can be paused
- **Data-driven content:** 60 decision cards (15 situations × 4 decisions) are stored as data and turned into the interface by code
- **Accessibility:** keyboard play (press 1, 2 or 3), a skip link, screen-reader announcements and descriptions for the animated pitch, visible focus outlines, and support for the "reduce motion" setting
- **Responsive design:** the layout works on phones, and there's a printable report

## Honest limitations

- It's a teaching demonstration, not a scientific test of whether someone has learned soccer.
- The score is game feedback, not a validated measure of coaching ability.
- The pitch outcomes are scripted from your choices, not simulated or measured.
- It shows immediate transfer only. Retention would need a delayed test outside the page.

## Run it yourself

Download `index.html` and open it in any modern browser. No install is needed.

## License

**All rights reserved.** This was a university assignment, so it's here to view and play only. Please don't copy it, reuse any part of it, or submit it as coursework. See [LICENSE](LICENSE).
