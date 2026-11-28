# Development Postmortem — Catch The Stars

## Goals
Turn the existing Catch The Stars prototype into a small, polished browser game that can be opened directly from a public link, works on desktop and mobile, and explains its controls and credits clearly.

## What was built
- Start, playing, paused, won and lost game states.
- Score, best score, three lives, level progression and a 300-point win target.
- Keyboard and pointer/touch movement.
- Optional synthesized sound and decorative motion controls.
- Responsive layout, keyboard focus styling and screen-reader status announcements.
- Credits and in-page instructions.

## Challenges and decisions
- Kept the project dependency-free so it can be hosted as a static site without a build process.
- Removed remote font loading and used CSS/system-font styling so the game does not wait for third-party font requests.
- Used browser-native emoji for game objects instead of bundling external image files.
- Capped animation frame delta and pause the game when the browser tab becomes hidden to reduce unexpected jumps after tab switching.
- Preserved reduced-motion support and user-selectable sound/motion settings.

## Results
The final package contains a static HTML/CSS/JavaScript game and documentation. The game is designed to run without installation or a compilation step. A successful Vercel deployment and real-device checks should be recorded after publishing.

## Playtest evidence — complete after real testing
Do not invent tester names, quotes or outcomes. Ask at least three people to play for 2–3 minutes and record:
1. Tester alias (with permission) and device/browser.
2. Whether controls were easy to understand.
3. Whether catch/miss feedback was clear.
4. Difficulty feedback.
5. One suggested improvement and the change made, if any.

### Tester 1
- Alias/device/browser:
- Feedback:
- Improvement made:

### Tester 2
- Alias/device/browser:
- Feedback:
- Improvement made:

### Tester 3
- Alias/device/browser:
- Feedback:
- Improvement made:

### Summary
- Common feedback:
- Changes made:
- Remaining issues:
- Testing date:

## Next steps
- Complete the three-person playtest and document genuine feedback.
- Check the published game on at least one desktop and one mobile browser.
- Fix any issues found and republish the stable build.
