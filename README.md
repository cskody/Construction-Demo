# Summit Peak Construction Website

**A sleek, premium, luxury-industrial static website for Summit Peak Construction — Arizona's trusted construction company.**

---

## 🏗️ Project Overview

| Field            | Details                                        |
|------------------|------------------------------------------------|
| **Company**      | Summit Peak Construction                       |
| **Industry**     | Residential & Commercial Construction         |
| **Location**     | Greater Phoenix Metro & All of Arizona        |
| **Design Style** | Luxury Modern Industrial                       |
| **Tech Stack**   | HTML5, CSS3 (Custom Properties), Vanilla JS   |
| **Fonts**        | Montserrat (headings) + Inter (body)          |
| **Icons**        | Font Awesome 6.5                               |

---

## ✅ Completed Features

### Page Sections (7 Total)
1. **Hero Section** — Full-screen cinematic hero with parallax background, animated headline, sub-headline, dual CTA buttons, and inline mini-stats
2. **Services Section** — 5 service cards (Commercial, Residential, Remodeling, Roofing, Concrete & Framing) with hover effects, icons, feature lists, and a standalone CTA card
3. **About Section** — Split-layout with stacked image composition, experience badge overlay, 4 company pillars, and compelling copy
4. **Stats/Counter Section** — Animated counters (250+ Projects, 15 Years, 98% Satisfaction, 24/7 Support) on a dark industrial grid background
5. **Gallery Section** — 8-item masonry-style grid with category filters (All, Residential, Commercial, Renovation, Equipment), lightbox viewer, hover overlays
6. **Testimonials Section** — 5 realistic client reviews in responsive card grid with star ratings, avatars, and project type tags
7. **Contact Section** — Left panel with all contact details + service area badges; Right panel with fully validated quote request form

### Navigation & UX
- Fixed navbar with transparent-to-dark scroll transition
- Active section highlighting as you scroll
- Mobile hamburger menu with animated toggle and backdrop overlay
- Smooth anchor scrolling with 70px header offset
- Back-to-top button (visible after 500px scroll)

### Visual & Animation
- Scroll-triggered fade-up animations via IntersectionObserver
- Staggered entry delays on grid children
- Animated counter numbers (eased, 2.2s duration)
- Subtle hero parallax effect
- Hero background Ken-Burns zoom animation
- Gallery filter transitions with per-item stagger

### Gallery Lightbox
- Keyboard navigation (← → Esc)
- Touch/swipe support for mobile
- Smooth fade/scale image transitions
- Captions from gallery metadata

### Contact Form
- Client-side validation with field-level error messages
- Live re-validation on blur and change
- Loading spinner during "submission"
- Success confirmation banner with auto-dismiss
- HTML5 autocomplete attributes for UX

### Design System
- Full CSS custom properties token system (colors, spacing, shadows, radii)
- Mobile-first responsive breakpoints at 560px, 768px, 900px, 1024px
- Custom styled scrollbar
- Focus-visible accessibility ring
- `::selection` branded highlight

### Footer
- 4-column responsive grid (brand, quick links, services, contact)
- Social media icon links (Facebook, Instagram, LinkedIn, YouTube)
- ROC license badge
- Dynamic copyright year

---

## 📁 File Structure

```
/
├── index.html              Main HTML (all sections)
├── css/
│   └── style.css           Complete design system + all component styles
├── js/
│   └── main.js             Navigation, animations, counters, gallery, lightbox, form
└── README.md               This file
```

---

## 🌐 Page Entry Points

| URL          | Content                                     |
|--------------|---------------------------------------------|
| `/`          | Full single-page site                       |
| `/#home`     | Hero section                                |
| `/#services` | Services cards section                      |
| `/#about`    | About / company story section               |
| `/#stats`    | Animated stats counter section              |
| `/#gallery`  | Project gallery with filters                |
| `/#testimonials` | Client testimonials                     |
| `/#contact`  | Quote request form + contact info           |

---

## 🎨 Design Tokens (Color Palette)

| Token                 | Value       | Usage                      |
|-----------------------|-------------|----------------------------|
| `--color-black`       | `#0a0a0a`   | Deepest background         |
| `--color-dark`        | `#111111`   | Dark sections background   |
| `--color-charcoal`    | `#2c2c2c`   | Cards, footer accents      |
| `--color-orange`      | `#ff6b35`   | Primary accent / CTA       |
| `--color-orange-deep` | `#e85d2a`   | Hover state for orange     |
| `--color-off-white`   | `#f8f7f5`   | Alternate section backgrounds |
| `--color-white`       | `#ffffff`   | Cards, forms               |

---

## 🔧 Features Not Yet Implemented

- [ ] CMS or backend form submission (currently client-side only)
- [ ] Live chat widget integration
- [ ] Blog / News section
- [ ] Project detail pages (individual case studies)
- [ ] Google Maps API integration for service area map
- [ ] Portfolio pagination / "Load More" functionality
- [ ] Cookie consent banner
- [ ] Analytics tracking (Google Analytics / Meta Pixel)
- [ ] SEO meta tags / Open Graph / Schema.org markup
- [ ] PWA / Service Worker for offline support

---

## 📈 Recommended Next Steps

1. **Connect a form backend** — Use Formspree, Netlify Forms, or EmailJS to actually receive quote requests
2. **Add Google Analytics** — Track conversions and user behavior
3. **Add Schema.org markup** — LocalBusiness JSON-LD for SEO
4. **Expand gallery** — Add more real project photos as they become available
5. **Add case study pages** — Detailed project showcases for SEO and social proof
6. **Integrate Google Maps** — Embed an Arizona service area map in the contact section
7. **Performance optimization** — Add image lazy-loading with blur-up technique, WebP format

---

*Summit Peak Construction Website — Built with HTML5, CSS3 & Vanilla JS*
