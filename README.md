# Endwave Studio

Self-contained tools for making Endwave marketing materials. Each page is a single HTML file with its fonts, logos and export library built in, so it works on GitHub Pages or straight from your computer.

| Page | What it does |
|---|---|
| `index.html` | **Content Studio**: social post templates in square, portrait, story and LinkedIn/X sizes, plus an email signature generator and an A4 capacity quote. Templates: service spotlight, capacity pricing rate card, pricing table flyer (including the Uganda blended USD preset), reseller promo, promo/offer, tip carousel, go-live, network notice, event, coverage, testimonial, milestone, hiring and holiday greetings. |
| `partner-promo/` | **Partner Promo Generator**: the reseller promo template on its own, so capacity partners can make flyers for their resale packages without seeing internal templates. |
| `partnership-generator/` | **Partnership Announcement Generator**: Endwave × partner announcement posts with captions. |
| `assets/endwave-logo.png` | Logo used by copied email signatures, which need a public image link. |

## Publishing on GitHub Pages

Settings → Pages → Build and deployment → Source: **Deploy from a branch**, Branch: **main**, folder **/ (root)**. The tools will then be at:

- https://ateidevops.github.io/endwavestudio/
- https://ateidevops.github.io/endwavestudio/partner-promo/
- https://ateidevops.github.io/endwavestudio/partnership-generator/

## Contacts used in the templates

- Kenya: kenya@endwaveafrica.com, +254 792 000 088 (WhatsApp)
- Uganda: uganda@endwaveafrica.com, +256 700 617 624, +256 768 850 050
- Tanzania: tz@endwaveafrica.com

PDF and .zip downloads load jsPDF 2.5.1 and JSZip 3.10.1 from cdnjs. Offline, the pages fall back to PNG downloads and printing.
