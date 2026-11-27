<div align="center">

# 💾 Byte Saves the Day

**A voiced 3D storybook with Byte's Energy Hunt and Right & Left played between the pages.**

[![Live demo](https://img.shields.io/badge/▶_Play-live_demo-00C7B7?style=for-the-badge)](https://byte-save.vercel.app)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3_3D-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)

<img src="assets/coverpage.webp" width="100%" alt="Byte Saved the Day cover: a smiling white robot runs along a path carrying a parcel, with a futuristic city behind">

</div>

## About

**Byte Saves the Day** is an interactive 3D flipbook about Byte, a friendly robot with a busy day ahead. Narrated story videos fill the pages, and two short learning games are bound into the book. Young learners help Byte by telling **near from far** and **left from right**. The whole thing runs in the browser as a plain static site, with no build step.

## Highlights

- **A real 3D hardcover.** Tap Play and the cover swings open on its spine. Each page turns as a 3D leaf, with flip sounds.
- **Narrated story pages.** Four full-bleed story videos, each with a first-frame poster so the page appears straight away.
- **Byte's Energy Hunt** (after page 3). A tutorial teaches "near" and "far", then the child taps the pod near or far from Byte to collect energy cells. Eight cells fill the battery. Support fades round by round: early rounds give two tries and extra teaching, later rounds give one try, and the final rounds give no extra teaching.
- **Right & Left** (after page 4). The child picks Left or Right at each junction to deliver colour-coded parcels across six road layouts. A wrong house gets a barking dog and the level replays. A route board between levels shows each parcel delivered.
- **Games that take over the screen.** Each game opens full screen inside the book and turns to the next page when it is won.
- **Paced reading.** The Next arrow appears only when a page's narration ends or its game is finished. Pages already cleared stay unlocked when you go back.
- **Kind to narration.** The background music drops from 10% to 3% while a story video speaks.
- **Built for tablets.** Landscape lock with a rotate prompt, a two-stage preloader with a progress bar on the cover, and WebM/WebP/Ogg media to keep downloads small.

## How to play

1. Open the [live demo](https://byte-save.vercel.app) and turn your device to landscape.
2. Tap **Play** on the cover to open the book.
3. Watch each story page. The Next arrow lights up when the narration ends.
4. **Energy Hunt:** listen to the clue and tap the pod *near* or *far* from Byte. Collect eight cells to win.
5. **Right & Left:** tap **Left** or **Right** at each turn to bring the parcel to the matching house.
6. Finish both games to reach **THE END**, then tap **Replay** to read again.

## Tech stack

- **HTML5, CSS3 and vanilla JavaScript**: no framework and no bundler
- **CSS 3D transforms** for the hardcover, spine and page turns
- **HTML5 video** (WebM, VP9 and Opus) with poster frames for the story pages
- **Web Audio API** for page-flip sound effects, plus HTML5 audio for music and voice-over
- **iframes with a `postMessage` bridge** (`embed-bridge.js`) and the **Fullscreen API** for the embedded games
- **canvas-confetti** (bundled) for the Energy Hunt win screen
- **Google Fonts**: Fredoka, Patrick Hand, Caveat, Baloo 2, Poppins and Lilita One
- **Dev tooling (not deployed):** Node.js scripts, FFmpeg media conversion, Playwright tests
- Hosted on **Vercel**

## Run locally

The site is static, so any local web server works. The bundled dev server supports byte-range requests, which keeps video seeking the same as in production. It needs no installed packages.

```bash
git clone https://github.com/aniketchauhan-star/byte-save.git
cd byte-save
npm run serve          # serves the book at http://127.0.0.1:8080
```

Or use any static server, for example `npx serve .`.

To run the Playwright test suite:

```bash
npm install
npx playwright install chromium
npm test               # npm run test:report opens the HTML report
```

Other dev scripts: `npm run media` (convert media to WebM/WebP/Ogg, needs FFmpeg), `npm run manifest` (regenerate `asset-manifest.json`) and `npm run sfx-data` (rebuild `sfx-data.js`).

## Project structure

```text
byte-save/
├── index.html               # flipbook markup: 3D cover, pages, game overlay
├── styles.css               # theme, book, controls and animations
├── script.js                # flip engine, page list, gating, music, game embedding
├── preload.js               # two-stage asset preloader
├── sfx-data.js              # flip sounds inlined for Web Audio
├── asset-manifest.json      # generated asset list used by the preloader
├── assets/                  # story videos, poster frames, cover and Play button art
├── sfx/                     # page and cover flip sounds
├── LBD 1/                   # Byte's Energy Hunt (near and far)
├── LBD 2/Right-and-Left/    # Right & Left parcel delivery game
├── tests/                   # Playwright suite (dev only)
├── tools/                   # dev server, media converter, manifest generators
├── quarantine/              # original pre-optimisation media (not deployed)
└── IMPLEMENTATION_REPORT.md # development, optimisation and test notes
```

The metrics and media-size reports at the root (`*-metrics.json`, `media-size-report.*`) record load-time and file-size measurements. `.vercelignore` keeps all dev-only files out of the deployment.

## Credits

- Design & development: **Aniket Chauhan**, UI/UX Designer & Developer
- [Karan (Karan26-web)](https://github.com/Karan26-web): performance and transition fixes, including the cloud-curtain transitions, a lighter curtain for tablet GPUs, mobile audio, video restarts on page arrival, game iframe messaging and fullscreen, and the missing hint voice-over on "far" levels. Karan also added the Playwright regression tests for transition performance.
