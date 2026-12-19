# Room 404 • Night Edition — Team Vertex
Beauty & The Bug 2026 • BUG_04 • Ragebait UI

A single-page hostel panel where Miso, the sleeping cat, collects every point lost to the slipping controls. Save a dated postcard of your room and see exactly how much Miso pocketed.

## Run
Extract the entire archive and open index.html in a modern browser. Alternatively open the folder in VS Code and choose Open with Live Server on index.html. No packages, accounts, API keys or build steps. All visual assets ship with the project.

## Miso’s trials
Four challenges guard Lock, Reveal Labels, date selection and Save. The strip lets you clear the first three in any order. Save runs any remaining trials before writing settings. Ask for a hint whenever stuck. Closing a trial restarts only that puzzle. Reset or reload clears the trial stamps. Saved settings survive reload.

## Test the room
1. Move brightness and volume to the left to raise them. After a short grace period each falls one point per 450 ms while unlocked. Miso collects the actual loss. The desk monitor visualizes simulated volume.
2. Lock both levels. Manual changes still work. Unlock resumes the drift. Drift pauses while the tab is hidden or a dialog is open.
3. Press three remote keys to unlock Reveal Labels. Each key always selects the same scene. Try the duck for Monsoon or UFO for Orbit.
4. The calendar opens in January 1900. Left advances a month and right moves back. Select any date or Jump to Today to select the local date.
5. Save Settings locks the sliders, confirms storage and offers a PNG postcard. Reload to restore. Reset removes the saved room and returns to January 1900. Effects are a separate preference for this session.

## Architecture
index.html defines the controls and live header. style.css handles responsive layout. room.js maintains one room state, updates the controls and draws weather, brightness, the monitor and Miso's stolen points over room.png with Canvas 2D. The postcard is generated locally from the rendered frame. Optional synthesized cues are off by default. Reduced motion freezes ambient movement.

## Deployment
Upload the five files at the repository root, preserving names and case. In GitHub Pages choose Deploy from a branch, main and /(root). Commit edits to the same branch to update. Keep a local backup before changes.

## Scope and credits
Simulated devices and date only. No hardware, alarm delivery or real volume playback. Storage is browser and origin specific. Private browsing or file URLs may restrict persistence. Use Live Server or GitHub Pages for a consistent origin. Emoji appearance varies by device.
Team Vertex used ChatGPT for concept development, code, testing and the generated isometric room artwork.

## Night Edition
Use the three floating pins to toggle the bedside light, mute or restore the simulated speakers, or reclaim up to nine points from Miso. Reclaim fills brightness first, then volume. Lock first or the points start slipping again. The stash meter fills at 200, the combined slider capacity. The counter can keep growing. Hide pins to see the illustration unobstructed.

Study, Sleep and Cinema set the scene and both levels. Undo preset restores the levels and scene from before the last preset once. The active lock state stays unchanged. The local clock uses the device time. Effects are short optional electronic cues activated by a user tap. This is a 2D canvas with an isometric render.

## Postcard compatibility update
The artwork is embedded in room.js so local file URLs do not taint the export canvas. The preview uses the canvas directly. If the browser blocks PNG serialization, an SVG download remains available.

## Miso update
Miso watches pointer movements, pretends to sleep when locked and reacts to rapid taps. Both simulated levels warn at 10% or below. Four presses on DO NOT PRESS open the shelter. Donate the stash or restore as many points as fit. Either ending locks the levels. Save Settings to persist the result. Reset clears the sequence. Motion follows the device's reduced motion preference.
Miso uses the curled kitten from the room illustration with SVG expressions, pointer tracking and gentle breathing.

## Miso cam
Select Miso cam for a close-up. Lock to see the sleeping pose. Unlock to restart theft. Tap Miso to reclaim up to nine points. Room view restores the full scene. Keep room.png beside index.html.
Calendar twist — Tap a date, then the gold paw to evict Miso. Save also confirms a pending date. Changing months cancels a pending nap. Jump to Today sets today instantly.

## Rage update
Faster theft: grace drops to 3.5 s and every third slider release makes Miso's tail slip off 4 points. Lock jams twice out of three tries and costs up to 5 brightness. Jump to Today dodges the mouse twice. Save Settings sticks at 99% for a couple of seconds. Every fourth eviction moves your date one day forward. The month arrows swap sides every tenth click. Miso+ Premium pops up with a runaway close button, and Subscribe costs 10 points. The tab title guilt-trips you, and leaving with unsaved changes asks for confirmation.

## Frustration update
Every 12th slider nudge drops 3 points. Month arrows go the wrong way every 7th click. Revealed labels expire after 6 s. Undo preset buffers on every other press. Presets give Miso almost no grace time. Every third reclaim is a bite that costs 3 more points. Reset asks three times and the question times out after 2.5 s. Locks are picked after 60 s. Returning to the tab costs 5 points of rent. A cookie banner offers a huge Accept and a tiny three-step Reject.

## Ridiculous update
Everything follows fixed, stated rules: nothing is random, nothing flashes or shakes, and there is no real audio. Lock needs three presses and says how many it has counted. Brightness and volume also read in candles and squeaking mice. The remote's nine buttons rotate one seat after every press while each icon keeps its scene. The calendar states how many months away today is, and an unset reminder reads "assumed never". The header clock adds Miso time, which runs seven times faster.

## Study entrance exam
Switching into Focus via Study or the coffee key starts a nine-answer attention test. Follow the current instruction for word, ink or frame. Every three correct answers earns a checkpoint during the exam. Closing cancels the attempt. Study sets brightness to 95 and volume to 12. Coffee changes mode only.
