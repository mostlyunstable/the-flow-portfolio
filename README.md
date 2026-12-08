# The Flow — Mayank Kumar's Portfolio

Personal site of **Mayank Kumar**, AI engineer, backend engineer and builder based in Greater Noida, India.

> I build things. I make them work.

It's one HTML file, with no framework, build step or dependencies apart from Google Fonts.

---

## Highlights

**Dot-matrix name.** The hero draws `MAYANK KUMAR` as a field of dots on a canvas.
- On load, the dots rise from below and settle into the name, left to right.
- The cursor pushes nearby dots away. Pushed dots turn orange and spring back.
- On scroll, the dots drift upward and fade out. The animation loop stops once the hero is off screen.

**Live "now" panel.** Instead of a photo, the hero shows:
- the current time in Greater Noida (IST)
- what I'm working on right now
- what I'm into

**Editorial layout.** A 12-column grid, thin rules instead of cards, large serif headlines, and one orange accent on a black background.

**Restrained motion.**
- Sections fade up as they enter the screen.
- The process line fills as you scroll.
- Project rows get an underline on hover, and the other rows dim.

## Sections

| # | Section | What's there |
|---|---|---|
| — | Hero | Dot-matrix name, live clock, headline |
| 01 | Work | Client sites and engineering projects, each with a direct link |
| 02 | About | How I work and what I focus on |
| 03 | What I Build | AI systems, automation, backend, experiments |
| 04 | Process | Understand → Explore → Build → Improve |
| 05 | Experience | Roles and dates |
| 06 | Contact | Email, LinkedIn, GitHub |

## Tech

- **HTML, CSS and vanilla JavaScript**, all in `index.html`
- **Canvas 2D** for the dot-matrix name
- **IntersectionObserver** for reveals, the active nav link, and pausing the animation
- **`Intl.DateTimeFormat`** for the IST clock
- **Fonts** from Google Fonts:
  - Instrument Serif for headlines
  - Geist for body text
  - Geist Mono for labels
  - Big Shoulders Display for the dot matrix

## Accessibility & performance

- A skip link, semantic landmarks, and a real `h1` that screen readers can read. The canvas is hidden from them.
- Keyboard navigation with visible focus rings. The mobile menu closes on `Esc`, and the page behind it can't be tabbed into while it's open.
- `prefers-reduced-motion` support: the name appears already in place, and nothing animates.
- Text contrast is at least 4.5:1 against the background.
- No images. Each dot is a pre-drawn image stamped with `drawImage`, which is fast on desktop and phones, and the animation sleeps once the name settles. A touch, cursor or scroll wakes it, and it never runs while the hero is off screen.
- On touch screens, dragging sideways across the name pushes the dots, while vertical swipes still scroll the page. Hover effects only apply on devices with a mouse, so nothing stays "stuck" after a tap.
- SEO: meta description, Open Graph tags and `Person` structured data.

## Run locally

```bash
git clone https://github.com/mostlyunstable/the-flow-portfolio.git
cd the-flow-portfolio
python3 -m http.server 4317
```

Then open http://localhost:4317. You can also open `index.html` directly in a browser. It needs an internet connection for the fonts.

## Deploy

It's a static file, so any static host works.

**GitHub Pages:**
1. In the repo, go to **Settings → Pages**.
2. Under **Source**, choose **Deploy from a branch**.
3. Pick `main` and `/ (root)`.

The site will be at `https://mostlyunstable.github.io/the-flow-portfolio/`.

**Netlify or Vercel:** import the repo. There's no build command, and the output folder is the repo root.

## Editing

Everything lives in `index.html`.

| To change | Look for |
|---|---|
| Colours | The `:root` variables at the top of the `<style>` block (`--bg`, `--fg`, `--accent`, …) |
| The name in dots | `const lines=['MAYANK','KUMAR']` in the script |
| Dot size, spacing, cursor reach | `gap`, `r` and `R` in the dot-matrix script |
| Projects | The `<ul class="work-list">` block |
| Experience | The `<ol class="exp">` block |
| Contact links | The `<ul class="channels">` block and the mobile menu footer |

## Contact

- Email: [kumarmayank3689@gmail.com](mailto:kumarmayank3689@gmail.com)
- LinkedIn: [mayank-kumar-01962432b](https://www.linkedin.com/in/mayank-kumar-01962432b/)
- GitHub: [mostlyunstable](https://github.com/mostlyunstable)

---

© 2026 Mayank Kumar
