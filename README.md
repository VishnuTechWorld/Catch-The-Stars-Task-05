# Catch The Stars — Published Game Capstone (Task 05)

A small browser arcade game built with plain HTML, CSS and JavaScript.

## Play
Open the deployed public game URL in a modern browser. No installation or build step is required. To run locally, open `index.html` or use VS Code Live Server.

## Controls
- **Left / Right Arrow** or **A / D**: move the basket.
- **Touch / drag** inside the game area: move the basket on mobile.
- **Escape**: pause while playing.
- Use the on-screen **Sound** and **Motion** buttons to change preferences.

## Rules
Catch stars for 10 points each. Every 100 points increases the level. Reach 300 points to win. Missing 3 stars ends the round. Best score and sound/motion preferences are stored locally in the current browser.

## Accessibility
Keyboard controls, visible focus styles, an announced status region, a labelled game area, sound control, reduced-motion control, and `prefers-reduced-motion` support are included. Touch controls are supported on mobile.

## Performance and loading
The project has no build dependencies, external image assets, external audio files, or external font downloads. CSS visuals and browser-native emoji keep the package lightweight. The animation loop uses `requestAnimationFrame` with a capped frame delta, and the game pauses when the browser tab becomes hidden.

## Credits and licensing
See [CREDITS.md](CREDITS.md). The project uses original HTML/CSS/JavaScript authored for this game and Unicode emoji rendered by the user's platform. No third-party media files are bundled.

## Postmortem
See [POSTMORTEM.md](POSTMORTEM.md). Complete the playtest section using real testers before claiming user-testing results.
