# Bluebook Junction Nepal — Website Developer README
## Version: Demo v1.0 | Built with HTML · CSS · JavaScript

---

## 📁 FILE STRUCTURE

```
bluebook-junction/
├── index.html          ← Homepage
├── about.html          ← About Us page
├── services.html       ← Services detail page
├── process.html        ← How It Works / Process page
├── pricing.html        ← Pricing Information page
├── faq.html            ← Full FAQ page
├── blog.html           ← Blog / Articles page
├── contact.html        ← Contact page (form + map + info)
├── track-status.html   ← Track Renewal Status page
├── css/
│   └── style.css       ← All styles (single shared stylesheet)
├── js/
│   └── main.js         ← All JavaScript (shared across pages)
└── assets/             ← Add real photos/icons here later
    ├── images/
    └── icons/
```

---

## 🚀 QUICK START

Open `index.html` in any browser — no build tools or server required.
All CSS and JS are local and self-contained. Google Fonts load from CDN.

---

## ✅ BEFORE GOING LIVE — Developer Checklist

### 1. Replace Phone Number
Search & replace `9779800000000` with the real WhatsApp/phone number.
Present in: all HTML files and js/main.js

### 2. Replace WhatsApp Links
All WhatsApp links use `https://wa.me/9779800000000`
Replace `9779800000000` with real number (no + sign, include country code).

### 3. Replace Demo Images
Current images use Unsplash free URLs. Replace with real business photos later.
Image tags all have descriptive `alt` text already written.

### 4. Update Contact Details
In all footer sections and contact.html:
- Phone: `+977 98-00000000` → real number
- Address: `Pokhara, Gandaki Pradesh, Nepal` → exact address
- Office hours → confirm actual hours

### 5. Update Google Maps Embed
In contact.html, replace the Google Maps iframe src with the actual business location embed URL from maps.google.com.

### 6. SEO Meta Tags
Each page has unique title + meta description. Update canonical URLs:
`<link rel="canonical" href="https://www.bluebookjunction.com.np/page.html" />`
Add real domain once known.

### 7. Add Real Logo
Replace `.logo-icon` text "BJ" with an `<img>` tag pointing to the actual logo file.
Recommended: SVG or PNG, ~44×44px, white/gold version for dark header.

---

## 🎨 DESIGN TOKENS (CSS Variables — css/style.css)

| Variable | Value | Use |
|---|---|---|
| `--navy` | #0D1B3E | Primary brand, headers |
| `--navy-dark` | #081228 | Darker navy, footer bg |
| `--gold` | #C9A84C | Accent, CTAs, highlights |
| `--gold-light` | #E8C97A | Hover states, subtitles |
| `--gold-pale` | #FAF3E0 | Card backgrounds, badges |
| `--white` | #FFFFFF | Page background |
| `--grey-light` | #F5F6FA | Section backgrounds |
| `--wa-green` | #25D366 | WhatsApp button |

---

## 📑 SEO INFORMATION

### Page Titles & Meta Descriptions

| Page | Title | Meta Description |
|---|---|---|
| index.html | Bluebook Junction Nepal \| Bluebook Renewal Service | Bluebook Junction Nepal helps you renew your vehicle's bluebook quickly... |
| about.html | About Us \| Bluebook Junction Nepal | Learn about Bluebook Junction Nepal — a friendly, reliable vehicle document service... |
| services.html | Services \| Bluebook Junction Nepal | Bluebook renewal assistance, tax, insurance, fine checking, document support... |
| process.html | How It Works \| Bluebook Junction Nepal | 8-step renewal process — contact to document return... |
| pricing.html | Pricing \| Bluebook Junction Nepal | Bluebook renewal pricing depends on vehicle type, tax, fines, insurance... |
| faq.html | FAQ \| Bluebook Junction Nepal | Answers to common Bluebook renewal questions in Nepal... |
| blog.html | Blog \| Bluebook Junction Nepal | Guides on Bluebook renewal, tax, insurance, and fines in Nepal... |
| contact.html | Contact Us \| Bluebook Junction Nepal | Contact Bluebook Junction Nepal via call, WhatsApp, or Instagram... |
| track-status.html | Track Status \| Bluebook Junction Nepal | Check your Bluebook renewal status via WhatsApp... |

### Target Keywords
- bluebook renewal Nepal
- bluebook junction Nepal
- vehicle tax payment Nepal
- bike bluebook renewal Nepal
- car bluebook renewal Nepal
- scooter bluebook renewal Nepal
- vehicle document service Nepal
- bluebook tax and insurance Nepal
- bluebook renewal assistance
- how to renew bluebook Nepal

### Local SEO Tips
1. Register on Google Business Profile with address, phone, and hours
2. Use keyword "Pokhara" + "Nepal" in page content naturally
3. Add schema markup (LocalBusiness JSON-LD) to index.html
4. Build local backlinks from Nepal vehicle/transport directories
5. Encourage happy customers to leave Google reviews

### Suggested Blog Articles (for SEO traffic)
1. "How to Renew Bluebook in Nepal 2025 — Complete Guide"
2. "Bluebook Renewal Documents Needed in Nepal"
3. "What Happens If Bluebook Renewal Is Late in Nepal?"
4. "Vehicle Tax and Bluebook Renewal Guide Nepal 2025"
5. "Bike vs Car Bluebook Renewal — What's Different?"
6. "How to Check Bluebook Renewal Fine in Nepal"
7. "Best Way to Renew Bluebook Without Going to Office Nepal"

---

## 💡 JAVASCRIPT FEATURES

| Feature | Function |
|---|---|
| Sticky header with scroll detection | Auto in main.js |
| Mobile hamburger menu toggle | Auto in main.js |
| Active nav link highlighting | Auto by page filename |
| FAQ accordion open/close | Auto on .faq-question click |
| Scroll reveal animations | IntersectionObserver on .reveal |
| Contact form simulation | #contactForm submit handler |
| Copy-to-clipboard (track status) | copyTemplate() function |
| Floating WhatsApp button | HTML + CSS animation |

---

## 📱 RESPONSIVE BREAKPOINTS

| Breakpoint | Behaviour |
|---|---|
| > 1100px | Full desktop layout |
| ≤ 1100px | 2-column grids, footer 2-col |
| ≤ 900px | Single column, nav hidden, hamburger shows |
| ≤ 640px | Full mobile, stacked buttons, compact footer |

---

## 🔮 FUTURE IMPROVEMENTS (v2 suggestions)

1. **Nepali language toggle** — Add `np` language version of each page
2. **WhatsApp Chat Widget** — Embed official WA Business chat button
3. **Google Analytics** — Add GA4 tracking code to all pages
4. **Schema Markup** — Add LocalBusiness JSON-LD structured data
5. **Real Blog Articles** — Replace placeholder blog cards with full articles
6. **Instagram Feed Widget** — Embed live IG posts using official API
7. **Customer Review Section** — Add real Google reviews embed
8. **Service Area Map** — Visual map showing service coverage area
9. **Cookie Consent Banner** — For GDPR/privacy compliance
10. **PWA Support** — Add manifest.json + service worker for mobile app feel

---

## 📌 DISCLAIMER (include on all pages — already implemented)

> "Bluebook Junction is an independent service assistance provider.
> We are not a government office. We help customers with guidance
> and support related to Bluebook renewal and vehicle document services."

---

*Demo website built for Bluebook Junction Nepal · @bluebookjunction.np*
*Instagram: https://www.instagram.com/bluebookjunction.np*
