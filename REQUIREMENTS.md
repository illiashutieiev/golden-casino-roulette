# Golden Casino Roulette — Requirements

## Purpose

Provide a one-screen European roulette simulator for a Golden Casino party. Players use a single **Крутить** (“Spin”) button and see where the ball lands. The winning number and its pocket color appear inside the wheel.

## Functional requirements

| ID | Requirement |
| --- | --- |
| FR-01 | Display 37 numbered pockets in standard clockwise European order, with one green zero and the standard red and black number assignments. |
| FR-02 | Support pointer, touch, and normal keyboard activation of **Крутить**. Accept one spin at a time and make the same button available again after the ball settles. |
| FR-03 | Choose a new result for each spin. Give each pocket the same probability, 1 in 37. Choose the landing path, spin direction, and result reveal independently of the result. Avoid repeating the same landing on consecutive animated spins. |
| FR-04 | For a standard spin, rotate the wheel and ball in opposite directions and slow them down smoothly. The complete spin takes approximately 8 seconds. |
| FR-05 | In the final 2.6–3 seconds, show the ball leaving the outer track, bouncing over the dividers and hesitating between two lit pockets before it settles. Vary the path, for example by bouncing back up the slope, skipping several pockets, or hesitating at two dividers. The ball must remain visible throughout the landing. |
| FR-06 | Once the ball has settled, highlight its pocket and reveal the matching number in large animated digits at the center of the wheel. Show the pocket color and its name with the number. Keep the result visible until the next spin and announce it once to assistive technology. |
| FR-07 | After each result, play a Russian dealer call with the winning number, color, and even or odd. Call zero «Зеро, зелёное». The **Звук** switch controls playback and remembers the setting where storage is available. |

## Interface and distribution requirements

- Present a dark green and gold Golden Casino wheel with legible numbers. Place the spin button to the right when the viewport is wider than it is tall and below the wheel otherwise. Use the largest circle that fits the available wheel area.
- Provide a visible focus indicator and respect the system’s reduced-motion preference. With reduced motion enabled, present the final result immediately.
- Keep HTML, CSS, and JavaScript in a single self-contained `index.html`. Use Canvas 2D and native browser APIs. The page must open locally and run from static hosting with zero dependencies, network requests, or build steps.
- Embed the 37 MP3 calls and play them using Web Audio. The recordings use the [Russian Piper Denis voice](https://huggingface.co/rhasspy/piper-voices/blob/main/ru/ru_RU/denis/medium/MODEL_CARD).

## Run or deploy

1. Extract the ZIP and open `index.html` in a browser to run it locally.
2. To publish it, place `index.html` in the published root of any static web host and open the resulting URL. Select a plain static site when your host asks for a project type.
3. For a Smart TV, open the published URL in the built-in browser. The TV needs JavaScript and Canvas 2D support. Use the remote’s select button when the browser supports focus navigation, or the pointer if the TV provides one. TV browser support varies by model.

## Acceptance checks

- Start a spin and press the button again during motion. The first spin continues and produces a single result.
- Observe a direct landing and an adjacent-pocket landing over repeated spins. Both neighboring pockets light up when the ball hesitates near their divider. Once the ball settles, the winning number and color appear together and match the highlighted pocket, including green zero.
- Start a second spin after the result appears. The previous result clears and the ball leaves its previous resting position.
- Check portrait and landscape widths with a phone or a browser’s device preview. The wheel and button remain in view. On a TV, confirm the controls are readable and reachable with the intended remote.
- Use the keyboard to activate the button, then enable the operating system’s reduced-motion setting and check that the result appears immediately.
- With sound enabled, check that the dealer calls the winning number, color, and even or odd after the ball settles. Turn sound off during a call and confirm it stops. Start another spin and verify the result still appears silently.
