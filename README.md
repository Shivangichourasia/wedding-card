# Bride Digital Wedding Card — Final Deployment Build (v12)

## What's Included
- `index.html` — Complete interactive digital wedding invitation ready for static hosting (GitHub Pages, Netlify, Vercel, Cloudflare Pages, or any standard web server), wired to your Google Apps Script Web App URL for the **Blessings for the Bride & Groom** section.
- `GOOGLE_APPS_SCRIPT_SETUP.md` — Reference copy of the connected spreadsheet ID, Web App URL, and `Code.gs` script.
- `assets/` — All 9 `.webp` visual assets (`hero-mandap.webp`, `performer-dhol.webp`, `performers-dancers.webp`, `performers-shehnai.webp`, `poster-baraat.webp`, `poster-haldi.webp`, `poster-sangeet.webp`, `poster-tilak.webp`, and `venue-palace.webp`) plus `wedding-music.mp3`.

## Recent Updates
- **Google Sheet Webhook Connected:** Wired `https://script.google.com/macros/s/AKfycbwCp5IQq61NdzrawMlt5JLYlbZui7BqXfxrK6oxNW9esOhoBBOd7HOcdXEW9cXuDKhN/exec` into `BLESSINGS_SHEET_WEBHOOK_URL` inside `index.html` to save blessings to `https://docs.google.com/spreadsheets/d/1o-3Rp2lJDbsrcvWJLpBBdwnRcrr1iHQY7QZ5xWZxcAk/edit?usp=sharing`.
- **Blessings for the Bride & Groom Section:** Mandatory **Your Name** validation + **Your Blessing or Message** box + submit handler.
- **Removed PDF Download Button & PDF Asset:** Removed the **Download Card as PDF** button and `Dev_Aryan_Shivangi_Wedding_Card_v2.pdf`.
- **Calendar & Background Music:** Kept **Add to Google Calendar** and smart background music pause/resume on page leave/return.

## Deployment
Extract `Bride_Card_digital_v12.zip` preserving the `index.html` and `assets/` folder structure and upload the contents to your web host root.
