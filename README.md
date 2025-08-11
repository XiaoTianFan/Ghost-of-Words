## Ghost of Words (p5.js)

This repository hosts a minimal full-screen p5.js sketch suitable for GitHub Pages.

### Develop
- Edit `sketch.js` with your sketch logic.
- Open `index.html` in a browser (or serve via a simple static server) to test locally.

### Deploy to GitHub Pages
1. Commit and push to your repository on the `main` branch.
2. In GitHub: Settings → Pages → Source = Deploy from a branch → Branch = `main` and folder = `/ (root)`.
3. Wait for GitHub Pages to publish; then open the URL shown there.

`index.html` loads p5 from a CDN and uses `windowResized()` to keep the canvas full-screen.

