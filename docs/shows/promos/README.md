# Promos

Hosted promo files (images, audio) that gig emails link to.

## Layout

One folder per gig, named `YYYY-MM-DD-venue-name` (lowercase, no spaces, so email URLs stay clean):

```
docs/shows/promos/2026-12-16-wilmette-theatre/
  2026-12-16.png
  2026-12-16-holiday-show.mp3
```

URL: `https://www.kingsofewing.com/docs/shows/promos/2026-12-16-wilmette-theatre/2026-12-16.png`

`update_shows.py` copies each public gig's promo image from its `docs/social media/YYYYMMDD Venue/` folder into its subfolder here automatically.

## Legacy files (do not delete)

These four files also stay at the top level because emails that already went out point to them:

- `2026-06-24.png`, `2026-06-24-canceled.png` (Ridgeville emails)
- `2026-12-16.png`, `2026-12-16-holiday-show.mp3` (Wilmette email)
