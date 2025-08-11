### Ghost of Words — An Interactive Digital Poem (p5.js)

Ghost of Words is an interactive digital poem about the boundary between body and soul, inspired by Ludwig Wittgenstein’s “The limits of my language mean the limits of my world.” The piece treats one’s personal “world” as the soul and uses the artist’s own poetry as hidden text. A live webcam feed renders the viewer’s silhouette as a transparent “ghost,” becoming the key that reveals the otherwise obscured poetry. The act of standing before the work and moving within it turns self-reflection into a literal act of discovery.

### How it works
- Webcam and microphone:
  - Captures a live video feed at a coarse resolution (default 80×80), converts it to grayscale, and derives a per-cell opacity map.
  - Microphone level modulates the contrast of this map, influencing how much text is revealed.
- Text revelation:
  - A grid of rectangles covers the whole screen using the same background color but variable alpha. Where alpha is low, text beneath becomes visible; where high, the text is obscured. The viewer’s silhouette reduces alpha and reveals text.
- Poetry as moving text:
  - Lines are loaded from `textLines.csv` and concatenated until long enough to span the screen, then rendered as floating rows.
  - Each row has a consistent direction (left-to-right or right-to-left) and a fixed speed; a new line is spawned as the previous one’s tail enters the frame to keep a continuous flow.
- Full-screen, responsive:
  - The sketch fills the browser window and resizes with it. Press `f` to toggle fullscreen.

### Files
- `index.html`: Loads p5.js and p5.sound from cdnjs and includes `sketch.js`.
- `sketch.js`: Main sketch (webcam/mic input, alpha mask grid, floating text system).
- `style.css`: Full-bleed canvas, hidden scrollbars.
- `textLines.csv`: Your poetry lines (see format below).
- `.nojekyll`: Ensures GitHub Pages serves files without Jekyll processing.

### Data format: textLines.csv
- Place this file in the same directory as `index.html` and `sketch.js` (the project root).
- Must include a header row; the first column contains the lines. Example:
```csv
line
We want to explore the limits of language
Every word draws a border around a world
Silence outlines the rest
```

### Controls and interaction
- Keyboard:
  - `f`: Toggle fullscreen.
- Permissions:
  - Browser will request camera and microphone access.
  - Some browsers require a user gesture to activate audio input; if mic-reactive behavior seems inactive, click/tap the page once.

### Configuration (in sketch.js)
- Grid resolution: `j = 80`, `k = 80` (increase for finer silhouettes; decrease for performance).
- Rows/slots: `totalSlots = 30` (number of moving text rows).
- Text length: `TEXT_MULTIPLIER = 2` (how long each concatenated line should be relative to window width).
- Row speeds: random in `[3, 5]` pixels/frame per slot; direction fixed per slot (`ltr`/`rtl`).
- Background color: `background(17, 38, 56)`; overlay uses the same color with variable alpha.
- Optional font: uncomment `loadFont('Font.ttf')` and `textFont(font)` when you add a font file.

### Running locally
- Use a local server (required for camera/mic on most browsers):
  - Any static server works (e.g., VS Code Live Server, `npx serve`, `python -m http.server`).
  - Open the served URL (typically `http://localhost:PORT`), not `file://`.
- Grant camera/mic permissions when prompted.
