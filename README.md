# Min Hou's Academic Homepage

A clean, zero-dependency static academic homepage inspired by `acad-homepage` (`https://yimutianyang.github.io/`), ready to deploy directly to **GitHub Pages**.

## Files
- `index.html` — Main single-page academic homepage
- `assets/style.css` — Clean academic stylesheet (sticky masthead, sticky left sidebar, responsive mobile layout)
- `assets/avatar.svg` — Default circular monogram placeholder (replace with your own photo)
- `assets/CV_Min_Hou.pdf` — Latest 2-page CV linked directly from the sidebar

## Quick Customization
1. **Replace Avatar**: Put your photo as `assets/avatar.jpg` (or `.png`), then change `src="assets/avatar.svg"` in `index.html` to `src="assets/avatar.jpg"`.
2. **Deploy to GitHub Pages**:
   - Create a public GitHub repository named `<your-github-username>.github.io`.
   - Push all files in this directory to the `main` branch.
   - Open `Settings → Pages` and select `Deploy from a branch (main / root)`. Your site will be live at `https://<your-github-username>.github.io/` within 1–2 minutes.
