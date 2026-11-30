# For The Kids Foundation — Static Website

Plain static HTML/CSS/JS with **no build step**. This folder can be served as-is
by Vercel (or any static host). Built 2026-11-29 from the harvested Squarespace
site content in `../content/` and the Drive fact sheet in
`../content/drive/SUMMARY.md`. **Not yet deployed.**

## Preview locally

Any static file server works, for example from this folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

Or simply open `index.html` in a browser (navigation uses relative links).

## Page map

| File | Page |
|---|---|
| `index.html` | Home — mission line, three pillars, Back to School feature, flagship event |
| `our-mission.html` | About Us → Our Mission |
| `our-team.html` | About Us → Our Team (8 members with headshots) |
| `green-jacket-tournament.html` | Events → The Green Jacket Tournament (details, entry, sponsorship tiers) |
| `back2school-backpack-drive.html` | Events → Back2School Backpack Drive (2023–2026 results, 20 photos) |
| `upcoming-events.html` | Events → Upcoming Events |
| `scholarship.html` | Scholarship (2 × $1,000, Malden High School, deadline Apr 24, 2026) |
| `gallery.html` | Gallery (80 photos) |
| `get-involved.html` | Support → Get Involved (donate / volunteer / sponsor, contact block) |
| `supporters-sponsors.html` | Support → Supporters & Sponsors (24 sponsors) |

Shared files: `styles.css`, `script.js` (mobile nav toggle only).
Images live in `assets/img/` (gallery photos, team headshots, hero photo,
Malden High School image) and the logo is `assets/ftk-logo.webp`. All images
were downloaded locally from the old Squarespace CDN — nothing is hotlinked.
Note: Squarespace's CDN served WebP data under .jpg/.png names, so all image
files here use the `.webp` extension to match their actual format.

## Open items

- **GiveButter campaign URL needed.** The "Donate via GiveButter" button on
  `get-involved.html` currently points to `#` (disabled style) because the
  foundation's specific GiveButter campaign/page URL is not confirmed. The
  footer notes GiveButter and PayPal as donation options without linking them.
  Once the GiveButter URL is known, update the button in `get-involved.html`.
- **Domain not yet chosen.** The old domain (forthekidsfoundation.co) is no
  longer the foundation's. No domain is connected yet; deploy first on a
  temporary Vercel address for crew review, then connect the chosen domain.
- **Tournament signup form.** The old site used an embedded form that could not
  be harvested. The Green Jacket page currently directs signups/waitlist to
  email (forthekidsfndn@gmail.com); the 2026 tournament reached full capacity.
  Wire up a real form (e.g. the foundation's Google Form or GiveButter) when
  registration for the next tournament opens.
- **PayPal link.** PayPal is named as a donation option but no foundation
  PayPal donation URL is confirmed; add one when available.
- **Scholarship deadline** shown (April 24, 2026) is from the current live
  site; update when the next cycle's deadline is set.
