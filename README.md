# Endwave Studio

Self-contained tools for making Endwave marketing materials. Each page is a single HTML file with its fonts, logos and export library built in, so it works on GitHub Pages or straight from your computer.

| Page | What it does |
|---|---|
| `index.html` | **Content Studio**: social post templates in square, portrait, story and LinkedIn/X sizes, plus an email signature generator and an A4 capacity quote. Templates: service spotlight, capacity pricing rate card, pricing table flyer (including the Uganda blended USD preset), reseller promo, promo/offer, tip carousel, go-live, network notice, event, coverage, testimonial, milestone, hiring and holiday greetings. |
| `partner-promo/` | **Partner Promo Generator**: the reseller promo template on its own, so capacity partners can make flyers for their resale packages without seeing internal templates. |
| `partnership-generator/` | **Partnership Announcement Generator**: Endwave × partner announcement posts with captions. |
| `assets/endwave-logo.png` | Logo used by copied email signatures, which need a public image link. |

### Studio features

- **Brand & contacts** (button under the template picker): phone numbers, emails, website, logos and accent colour (Endwave orange `#F86000`) in one place. Every template, caption, signature and quote uses them. Settings are saved in the browser you set them in.
- **QR code**: optional QR on any post, linking to WhatsApp, the website or another link.
- **Captions in English, Kiswahili or both.** Standard template wording is translated; text you type yourself stays as written.
- **Batch from a spreadsheet**: download the CSV template, add one row per post, upload it and get one image per row in a .zip.
- **Video**: a 6-second MP4 of any post (WebM in browsers that can't record MP4).
- **Content calendar**: add posts with a date and time, then export Buffer bulk-upload CSVs (one per channel) and all the images as a .zip.
- **Price lists**: the pricing table flyer has presets for domains, hosting plans and Tanzania, with prices left blank to fill in.

## Publishing on GitHub Pages

Settings → Pages → Build and deployment → Source: **Deploy from a branch**, Branch: **main**, folder **/ (root)**. The tools will then be at:

- https://ateidevops.github.io/endwavestudio/
- https://ateidevops.github.io/endwavestudio/partner-promo/
- https://ateidevops.github.io/endwavestudio/partnership-generator/

## Contacts used in the templates

- Kenya: kenya@endwaveafrica.com, +254 792 000 088 (WhatsApp)
- Uganda: uganda@endwaveafrica.com, +256 700 617 624, +256 768 850 050
- Tanzania: tz@endwaveafrica.com

QR codes use qrcode-generator 1.4.4 (MIT), built into the page. PDF and .zip downloads load jsPDF 2.5.1 and JSZip 3.10.1 from cdnjs. Offline, the pages fall back to PNG downloads and printing.
