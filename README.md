# Ali & Mariam · Wedding countdown 🤍

A one-page wedding invitation with a live countdown to **Friday, 25 June 2027**.

Live site: https://alikhaled25720-ship-it.github.io/ali-mariam-wedding/

## Turn the live site on (one time)

1. **Settings → General → Danger Zone → Change repository visibility → Public**
   (skip this step if your account has GitHub Pro)
2. **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `(root)` → Save**

After about a minute the site is live at the link above.

## Edit the details

Everything you may need to change is in the `CONFIG` block at the top of the `<script>` in `index.html`:

| Field | What it is |
|---|---|
| `WEDDING_DATE` | Start time, Cairo time. 8:00 PM is a placeholder until the time is confirmed. |
| `venue.ar` / `venue.en` / `venue.address` | Hall name and address. Empty = "to be announced". |
| `mapUrl` | Google Maps link of the venue (powers **Open in Maps**). |
| `whatsapp` | RSVP number, digits only in international format, e.g. `2010XXXXXXXX`. Empty = guest picks the chat. |
| `hashtag` | Shown in the footer. |
| `music` | Upload a royalty-free `music.mp3` next to `index.html` and a music button appears. |

## Preview any moment

- `…/ali-mariam-wedding/#preview` shows buttons for **Live**, **−10s** (watch it hit zero), **Today** and **After**.
- `…/ali-mariam-wedding/?now=2027-06-25T19:59:50%2B03:00` opens the page at that exact moment.

## Files

- `index.html` – the whole page (HTML, CSS and JS in one file; fonts from Google Fonts)
- `couple.webp` – the caricature with a transparent background
- `og-image.jpg` – the link preview shown in WhatsApp
