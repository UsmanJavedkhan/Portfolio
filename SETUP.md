# Setup — what's done, what's left

Site: **Usman Khan — Full Stack Developer**

Run it:

```bash
python -m http.server 4321
```

---

## Done

- Name, email, location, timezone (`Asia/Karachi`), page titles, OG tags
- Your photo on the flip card (front and back) and the portfolio CTA avatar
- Hero: `USMAN` / `KHAN`, "Full Stack Developer", "Laravel · React · Vue"
- 6 skill cards covering full-stack work (stacking deck, sticky offsets 80 → 130px)
- Portfolio categories: **Web Applications / Frontend**
- Contact form → Gmail via Web3Forms; Cal.com booking popup in 3 places
- Testimonials, awards and stats marquee removed; work experience is your real role
- FAQ: 8 questions and answers written for dev work

---

## Left to do

### 1. Project screenshots — `assets/work/`

Your 10 GitHub projects are already in `js/work.js` with real names, descriptions,
tech stacks and repo links. What they **don't** have is real imagery — each tile is
a generated title card (project name + stack on a branded background).

**To use a real screenshot:** take one, save it over the matching file in
`assets/work/`, and change the `.svg` to your extension in `js/work.js`. Nothing
else needs touching. Landscape works best (the tiles are 1200×820).

| File | Project |
|---|---|
| `canopy-studio.svg` | CANOPY Studio |
| `rihef.svg` | RIHEF |
| `news-aggregator.svg` | News Aggregator |
| `ecommerce.svg` | E-Commerce |
| `cv-uploader.svg` | CV Uploader |
| `smile-compiler.svg` | SMILE Compiler |
| `file-uploader.svg` | File Uploader |
| `expense-tracker.svg` | Expense Tracker |
| `visa-passport.svg` | VisaPassport |

**Adding a project** — one entry in `js/work.js`:

```js
{
  t: 'img', s: 'my-project.png',
  title: 'Project name',
  desc:  'What it actually does, in one line.',
  stack: ['Laravel', 'Vue'],
  c:     ['web-apps'],
  repo:  'https://github.com/UsmanJavedkhan/...',
  live:  'https://...'          // omit if not deployed
}
```

Categories: `web-apps`, `frontend`. Grid, filters and counts update
automatically. `t: 'yt'` with a YouTube video ID also works.

**Two things to fix on GitHub:**

- The Cinematix deploy (`cinematix-online-movie-ticket-booki.vercel.app`) returns
  **404** — the deployment is gone. I left the project out until it's back; redeploy
  it and I'll add it.
- Only CANOPY Studio has a working live link. Deploying the others (Vercel is free
  for Vite apps) would make a real difference — a live demo beats a screenshot.

Also swap the 4 featured tiles on the homepage — `index.html`, under `.portfolio__grid`.

### 2. Content still on placeholder

Nothing. The testimonials, awards and stats marquee sections were removed, and
work experience now shows your real role.

Adding more roles: one `<div class="job">` each inside `.workexperience` in
`index.html`, newest first.

Adding skill cards: each needs a `--sticky-top` 10px higher than the previous
(they stack on scroll). Currently 80 → 130px.

### 3. Check my assumptions

I wrote the skill tool-lists from what you told me. Strike anything you don't
actually use — a few I inferred rather than got from you:

- OAuth, payment gateway integration (skill 05)
- Queues & scheduled jobs, Blade (skill 02)
- VPS hosting, SSL setup, deploy migrations (skill 07)
- Tailwind CSS (skills 01 and 03)

### 4. Before publishing

- [ ] Real domain in `<link rel="canonical">` and `og:url` — both files say `example.com`
- [ ] Social links in both footers are `href="#"`
- [x] ~~Paste your Web3Forms access key~~ — done, form delivers to
      `usmankhan12587@gmail.com`. Send one real submission from the deployed site to
      confirm end to end
- [ ] **Replace the hero background video.** `assets/video/abstract-white-...savetube.me_.mp4`
      came from the site this layout was rebuilt from, and the filename suggests it was
      pulled off YouTube. Licensing unclear — swap it for a loop you have rights to, or
      delete the `.hero-video` block
- [ ] Delete `_source/` — reference material only, must not ship
- [ ] Confirm the FAQ timelines (1–2 / 2–4 / 4–8 weeks) and post-launch support terms match what you actually offer
- [ ] Only claim awards, testimonials and roles that are genuinely yours

---

## 5. Contact form → your Gmail inbox

The form posts to [Web3Forms](https://web3forms.com), which emails each submission
straight to you. No server, no account dashboard, free up to 250 submissions a month.

**Status: configured.** The key is set in `js/main.js` and submissions go to
`usmankhan12587@gmail.com`. Submit the form once from the deployed site to confirm
delivery end to end.

**Notes**

- The key is visible in the page source. That is by design — it only lets someone post
  to your form, not read anything. Rotate it from the Web3Forms dashboard if it ever
  gets abused.
- A hidden `botcheck` honeypot field is already in the form. Bots that tick it get a
  success message and nothing is sent.
- The reply-to is set from the visitor's email, so you can reply straight from Gmail.
- **It only works over http/https** — opening `index.html` as a `file://` page will fail.
  Test through the local server.
- Leave the key blank and the form still works, falling back to a `mailto:` link.

## 6. Scheduling — Cal.com

**Status: configured.** `cal.com/dev-with-usman` is wired to three places:

| Where | Element |
|---|---|
| About section | "Schedule a call" button |
| Contact panel | "Book a 30-minute call" link |
| Footer (both pages) | "Book a call", next to the email |

Each opens Cal in a popup over the page. If the embed script fails to load, the
same element is still a plain link to your booking page — it never dead-ends.

To change the handle, search both HTML files for `dev-with-usman` (it appears in
`data-cal-link` and in the `href` right beside it — update both).

The popup's accent is set to your `#e27500` in the `Cal("ui", ...)` block at the
bottom of each page.

## 7. Interactive effects

Two React Bits-style effects, written in plain JS against the GSAP already on the
page. **No React, no build step, no new dependencies** — React Bits ships `.jsx`
components that would need a bundler, so these are ports rather than installs.

| Effect | Where | Tuning |
|---|---|---|
| **SplitText** | hero wordmark (`.left-title` / `.right-title`) | `initSplitText()` in `js/main.js` — `duration`, `stagger`, `yPercent` |
| **Magnet** | bottom-nav buttons + "Schedule a call" | `MAGNET_RADIUS` (70px), `MAGNET_STRENGTH` (0.32) |
| **TiltedCard** | the 9 portfolio cards (`.work-card__inner`) | `TILT_MAX` (8°), `TILT_SCALE` (1.02) |

**SplitText** wraps each character in a `<span class="split-char">` and staggers
them upward. It waits for the `preloader:done` event so the reveal is not played
behind the black preloader screen, with a 3.6s fallback if the preloader is
skipped. The original text is kept as an `aria-label`, and the spans are
`aria-hidden`, so screen readers still read "USMAN", not nine letters.

**Magnet** eases elements toward the cursor and springs them back. It opts out
entirely on touch devices (`hover: hover and pointer: fine`) — it is meaningless
there and costs scroll performance.

Both respect `prefers-reduced-motion`: the wordmark simply appears, and the
magnet never initialises.

**TiltedCard** rotates each card toward the cursor (max 8° on each axis), lifts it
2%, and sweeps a radial glare that follows the pointer. The glare is a `::after`
on the card, so it is clipped by the existing `overflow: hidden` and follows the
25px radius with no extra markup. `perspective` sits on each `.work-card`
individually, so cards tilt about their own centre rather than sharing one
vanishing point.

**To add either effect to something else**, put `data-magnet` or `data-tilt` on
it — no JS change needed.

## Where things live

```
index.html          homepage
portfolio.html      project grid
css/    base.css        tokens, fonts, reset
        sections.css    every homepage section
        portfolio.css   work grid + filters
        responsive.css  breakpoints (640 / 999 / 1000+)
js/     main.js         EMAIL + TIMEZONE at the top, all page behaviour
        work.js         project list
        testimonials.js testimonial list
        portfolio.js    grid render + filtering
assets/ img/ work/ video/
_source/            reference only — delete before deploy
```
