# Samali Bosa — Academic & Research Coaching

Static site for Samali's tutoring and research-coaching practice. No build step, no
dependencies, no server: plain HTML and one CSS file, designed to be served by GitHub Pages.

## Files

```
site/
  index.html          the whole site (hero, services, how, about, pricing, FAQ, booking, contact)
  assets/style.css    all styling
```

## Before this goes public — replace these

| Placeholder | Where | What it needs |
|---|---|---|
| `https://cal.com/samali-bosa/consult` | `index.html`, `#book` section | The real Cal.com event link (20-minute consult, Google Meet auto-created) |
| `https://formspree.io/f/REPLACE_ME` | `index.html`, `#contact` form | A Formspree form endpoint (free tier) |
| Pricing: $95 / $850 / $80 | `#pricing` | Confirm or change — these are proposals, not her numbers |
| No testimonials yet | — | Deliberately absent. Add real ones only, with permission and a name/initials |

**Contact details:** her CV lists a personal mobile and a Fuse Consulting email. Neither is
published here on purpose — a public site should use a dedicated business address, not her
personal phone. Decide the address before launch.

## Preview locally

Open `index.html` in a browser. That's it.

## Deploy to GitHub Pages

1. Create the repository (name suggestion: `samali-tutoring`), public.
2. From this folder:
   ```bash
   git init
   git add .
   git commit -m "Initial site"
   git branch -M main
   git remote add origin https://github.com/<user>/samali-tutoring.git
   git push -u origin main
   ```
3. Repository **Settings → Pages → Source: Deploy from a branch → main / (root)**.
4. Wait for the green check, then **verify the live URL** — `https://<user>.github.io/samali-tutoring/`
   — not the local file. A successful push is not a successful deploy.

Custom domain later: add a `CNAME` file containing the domain, then point a CNAME DNS record at
`<user>.github.io`.

## Content rules (non-negotiable)

- **No outcome guarantees.** No "guaranteed pass", no "distinction", no grade promises.
- **No writing service.** Coaching and feedback on the student's own work. The FAQ says this
  explicitly and it should stay that way — it protects her academic position.
- **No invented credentials or testimonials.** Everything in `#about` comes from her CV.
- British/South African spelling in the copy (programme, organisation, centre).

## Design notes

- Deep forest / cream / brass palette, serif headings — academic rather than startup.
- No external fonts, scripts or trackers: the page loads with zero third-party requests.
- `scroll-padding-top: 88px` on `html` keeps anchor jumps from hiding headings under the
  sticky header. If the header height changes, change that value with it.
- Responsive down to 360px; nav links collapse to the single "Book a call" button on mobile.
