# NEON AURA AR

![Two neon hand skeletons joined by glowing lines, with sparks at the fingertips](preview.webp)

*The app's own effects, drawn here from simulated hand positions instead of a camera.*

Browser-based AR hand-tracking experience. Hold your hands in front of the camera and watch neon effects react to your movements.

## Live Demo

[ibahaaaldin.github.io/NEON-AURA-AR](https://ibahaaaldin.github.io/NEON-AURA-AR/)

## Features

- Real-time hand tracking via MediaPipe Hands (up to 2 hands)
- Neon skeleton + particle sparks at fingertips
- Matrix rain background that reacts to hand velocity
- Cross-hand lightning and gradient lines
- Mandala drawing when both hands are visible
- Pinch gesture triggers shockwave + zap sound
- 5 themes: Rainbow, Cyberpunk, Lava, Ocean, Galaxy
- Custom color theme picker
- Screenshot (PNG) and screen recording (WebM)
- Trail/draw mode — let fingertip trails accumulate
- Mobile support with front/rear camera toggle

## How to Use It

1. Open the demo, press **Enter Experience** and allow the camera.
2. Hold one or both hands in front of it.
3. Pinch your thumb and index finger for a shockwave.
4. Pick a theme at the bottom. The buttons on the right take a screenshot, record, keep trails or clear the canvas.

You need a camera and an internet connection, because the hand-tracking model loads from a CDN.

## Run Locally

Requires a local server (ES modules need CORS headers):

```bash
npx serve .
```

Then open `http://localhost:3000`.

## Stack

Vanilla HTML, CSS and JavaScript with no build step. Hand tracking is [MediaPipe Hands](https://github.com/google-ai-edge/mediapipe), loaded from a CDN.

## Project Structure

```text
index.html        Page, HUD and buttons
style.css
js/main.js        State, themes and the render loop
js/mediapipe.js   Camera and hand tracking
js/gestures.js    Pinch, open hand and fist
js/effects.js     Particles, shockwaves and the background
js/audio.js       Sound
js/capture.js     Screenshot and recording
```

## Author

**Bahaa Mohammed** — Full-Stack Developer & AI-Augmented Engineer, Dubai UAE

- Portfolio: [ibahaaaldin.github.io](https://ibahaaaldin.github.io)
- GitHub: [@IBahaaaldin](https://github.com/IBahaaaldin)
- LinkedIn: [ibahaaaldin](https://www.linkedin.com/in/ibahaaaldin)
- Instagram: [@ibahaaaldincoding](https://www.instagram.com/ibahaaaldincoding)
