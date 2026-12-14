# KC — Kwonminsik Company Website

Static website built from the supplied KC design assets.

## Local preview
Open `index.html` in a modern browser. For best results, run a local static server:
- VS Code: install/use Live Server, then open `index.html`
- Python: `python -m http.server 8000` and visit `http://localhost:8000`

## GitHub Pages
1. Create a GitHub repository.
2. Upload the contents of this folder (keep `index.html`, `styles.css`, `script.js`, and `assets/` together).
3. In repository Settings → Pages, choose Deploy from a branch.
4. Select `main` and `/ (root)`, then Save.

## Interactions
- Scroll wheel / trackpad moves between full-screen Home, About, and News panels on desktop.
- The Home "SCROLL TO EXPLORE" cue advances to About on hover (and on click).
- Header ABOUT / NEWS links jump to the matching panel.
- About panel arrows navigate up/down.
- Mobile uses natural vertical scrolling; touch swipe works.
- YouTube and Instagram footer links open the official KC profiles in a new tab.

## Fonts
- Impact is used for the upper-left wordmark text and selected display text.
- Pretendard is loaded from jsDelivr.
- The stylesheet requests `"Bitro Core"` for ABOUT / NEWS headings. To guarantee the exact face on GitHub Pages, place a licensed `BitroCore.woff2` in `assets/fonts/` and add an `@font-face` declaration in `styles.css`.
- If you have a licensed AppleSDGothicNeoEB00 font file, it can be added similarly; the social links currently use a bold system sans fallback.

All image assets in `assets/` are the files supplied for this KC project.
