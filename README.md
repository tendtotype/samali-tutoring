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
| Pricing | — | Deliberately **not published**. Fees are given on the free consult; the FAQ says so |
| No testimonials yet | — | Deliberately absent. Add real ones only, with permission and a name/initials |

**Contact details:** her CV lists a personal mobile and a Fuse Consulting email. Neither is
published here on purpose — a public site should use a dedicated business address, not her
personal phone. Decide the address before launch.

## Preview locally

Open `index.html` in a browser. That's it.

## Deploy to GitHub Pages

**Live site:** https://tendtotype.github.io/samali-tutoring/
**Repo:** https://github.com/tendtotype/samali-tutoring (public, branch `main`, Pages from root)

Pages is already configured — deploying is just a push:

```bash
git add -A && git commit -m "<what changed>" && git push
```

Then wait for the Pages build and **verify the live URL**, not the local file:

```bash
gh api repos/tendtotype/samali-tutoring/pages/builds/latest --jq .status   # want: built
curl -s https://tendtotype.github.io/samali-tutoring/ | grep -c "<the new string>"
```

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
