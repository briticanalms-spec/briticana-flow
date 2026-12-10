# Briticana LMS · Student Journey showcase

An animated, scroll-driven tour of the student portal (built from `briticana-lms-stage1`), shown on a laptop or a phone.
It is a static site: `index.html` + `assets/crest.png`. No build step.

## Use it
- It plays by itself like a video. The page never scrolls: one scroll flick, swipe or → / ← moves one step. Click the timeline at the bottom to jump to any step.
- **Laptop / Mobile** toggle at the top (keys `L` / `M`).
- **Pause / Play** (`A`) stops or resumes the tour. **Replay** (`R`) restarts the current step.
- `H` hides the header and step markers for a clean screen recording.

URL options (good for recording a video):
- `?device=phone` or `?device=laptop`
- `?autoplay=0` opens paused (it plays by itself otherwise)
- `?clean=1` hides the controls
- `?step=6` opens a given step

Example: `index.html?device=phone&autoplay=1&clean=1`

To record a video: open the page full screen, start your screen recorder (Windows: Win + Alt + R with Xbox Game Bar, or OBS),
then load it with `?autoplay=1&clean=1`.

## Enrol button
The last step has a "Start your internship" button. It opens the Apply Now page (`https://www.briticana.us/internships`), set in `CTA_URL` in `index.html`.

## Deploy (pick one)
- **Cloudflare Pages** (wrangler is already installed in the parent folder):
  `npx wrangler pages deploy lms-journey --project-name briticana-journey` (run from the `workflow` folder)
- **Netlify**: drag the `lms-journey` folder onto https://app.netlify.com/drop
- **Vercel**: `npx vercel lms-journey`

## Run locally
`python -m http.server 5178 --directory lms-journey` then open http://localhost:5178
