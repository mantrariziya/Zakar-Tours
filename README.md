# Zakar Tours

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap_5-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![jQuery](https://img.shields.io/badge/jQuery_3.6-0769AD?style=for-the-badge&logo=jquery&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

A fully static, responsive travel agency website for Zakar Tours, Surat, Gujarat — covering global and domestic tour packages with detailed itineraries.

## Why This Project?

Zakar Tours had no web presence. Customers had to call or visit in person to get package details, pricing, and itineraries. This website solves that by putting all tour information — destinations, packages, services, and contact — online in a fast, fully offline-capable static site with zero server dependency.

## Features

| Feature | Description |
|---------|-------------|
| Hero Slider | Full-width image slider on homepage using WOW Slider |
| Global Tours | 11 international destinations with dedicated listing pages |
| Domestic Tours | 9 Indian destinations with dedicated listing pages |
| Package Detail Pages | 30 individual tour packages with full itinerary details |
| Services Page | 7 services listed with icons — Passport/Visa, Air Ticket, Rail Ticket, Hotel Booking, Forex Exchange, Water Park & Resort, Tour Packages |
| Responsive Navbar | Mobile-friendly navigation with dropdown menus using MeanMenu |
| Image Gallery | Per-package gallery using Magnific Popup lightbox |
| Testimonials | Customer reviews carousel using Owl Carousel |
| WhatsApp Button | Fixed floating WhatsApp contact button |
| Google Maps | Office location embedded in footer |
| Scroll to Top | Smooth scroll-to-top button |
| Fully Offline | All assets self-hosted — no CDN, no external dependencies |

## Tech Stack

| Library | Version | Purpose |
|---------|---------|---------|
| HTML5 | — | Page structure |
| CSS3 | — | Styling |
| Bootstrap | 5 | Responsive grid and components |
| jQuery | 3.6.0 | DOM manipulation |
| jQuery UI | — | UI interactions |
| Owl Carousel | — | Testimonials carousel |
| WOW Slider | — | Hero image slider |
| MeanMenu | — | Mobile navigation |
| Magnific Popup | — | Image lightbox gallery |
| Animate.css | — | Scroll animations |
| Selectize.js | — | Custom select inputs |
| Flaticon | — | Icon font |
| Icofont | — | Icon font |
| Google Fonts (local) | — | Oswald, Satisfy, Slabo 27px — self-hosted |

## Project Structure

```
zakar-tours/
├── index.html                  # Homepage
├── about.html                  # About Us
├── services.html               # Services
├── contact.html                # Contact Us
│
├── tours/                      # Tour category listing pages (20 pages)
│   ├── bali.html
│   ├── maldives.html
│   ├── bali-singapore.html
│   ├── dubai.html
│   ├── thailand.html
│   ├── singapore-malaysia.html
│   ├── mauritius.html
│   ├── europe.html
│   ├── srilanka.html
│   ├── bhutan.html
│   ├── nepal.html
│   ├── kerala.html
│   ├── himachal.html
│   ├── andaman.html
│   ├── sikkim.html
│   ├── leh-ladakh.html
│   ├── goa.html
│   ├── uttarakhand.html
│   ├── south-india.html
│   └── golden-triangle.html
│
├── packages/                   # Individual tour detail pages (30 pages)
│   ├── paradise-bali.html
│   ├── maldives.html
│   ├── bali-singapore.html
│   ├── dubai-delight.html
│   ├── magical-bangkok-pattaya.html
│   ├── phuket-krabi-hidden-gems.html
│   ├── grand-thailand-tour.html
│   ├── far-east-delight.html
│   ├── love-birds-mauritius.html
│   ├── italian-escape.html
│   ├── lovely-swiss-with-paris.html
│   ├── european-bonanza.html
│   ├── eternal-sri-lanka.html
│   ├── happiest-nation-bhutan.html
│   ├── spiritual-nepal.html
│   ├── kerala-birds-eye-view.html
│   ├── ever-beautiful-kerala.html
│   ├── gods-own-country-kerala.html
│   ├── short-break-himachal.html
│   ├── himachal-gateway.html
│   ├── grand-himalayan-endeavor.html
│   ├── dazzling-andaman.html
│   ├── memories-of-andaman-nicobar.html
│   ├── land-of-mystical-mountains.html
│   ├── leh-ladakh-expedition.html
│   ├── adventurous-leh-from-srinagar.html
│   ├── go-goa-gone.html
│   ├── mesmerizing-uttarakhand.html
│   ├── south-indian-escape.html
│   └── famous-golden-triangle.html
│
├── assets/
│   ├── css/                    # All stylesheets
│   ├── js/                     # All scripts
│   ├── fonts/
│   │   ├── Flaticon.*
│   │   ├── icofont.*
│   │   └── local/              # Self-hosted Google Fonts
│   ├── images/                 # UI images, shapes, service icons
│   ├── logo/                   # Site logo files
│   ├── slider/
│   │   ├── images/             # Hero slider images
│   │   └── tooltips/           # Slider thumbnail previews
│   └── slider-engine/          # WOW Slider engine files
│
├── uploads/
│   ├── destination/            # Destination banner images
│   ├── packages/               # Package thumbnail images
│   └── gallery/                # Package gallery images
│
└── img/
    └── whatsappicon.png
```

## Getting Started

This is a fully static website — no build tools, no server required.

**Option 1 — Open directly:**
```
Open index.html in any browser
```

**Option 2 — Local server (recommended):**
```bash
# Using Python
python3 -m http.server 8000

# Using VS Code
Install "Live Server" extension → Right click index.html → Open with Live Server
```

Then visit `http://localhost:8000`

## Security

- No backend, no database — zero server-side attack surface
- No external CDN dependencies — all assets self-hosted
- No real credentials or API keys in codebase
- Contact details in HTML are placeholder/demo data only

## Roadmap

- Add enquiry form with backend integration
- Add WhatsApp chat widget with real number
- SEO meta tags per page (title, description, OG tags)
- Convert to a CMS-driven site for easy package management

## Author

[![GitHub](https://img.shields.io/badge/GitHub-mantrariziya-181717?style=flat&logo=github)](https://github.com/mantrariziya)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-mantra--riziya-0A66C2?style=flat&logo=linkedin)](https://linkedin.com/in/mantra-riziya-7aa1752b6)
[![Email](https://img.shields.io/badge/Email-riziyamantra@gmail.com-D14836?style=flat&logo=gmail)](mailto:riziyamantra@gmail.com)

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
# Zakar-Tours
