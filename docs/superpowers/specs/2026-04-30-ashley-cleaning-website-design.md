# Cleaning Services by Ashley — Website Design Spec
**Date:** 2026-04-30
**Status:** Approved

---

## Overview

A static one-page website for **Cleaning Services by Ashley**, a residential and commercial cleaning business serving the northwest Chicago suburbs (Streamwood/Bartlett area, IL). The site is a revamp of the existing site at cleaningservicebyashley.com and will be hosted on **Netlify**.

**Technical approach:** Pure HTML + custom CSS + vanilla JS. No frameworks, no build step, no external CSS libraries. Google Fonts for typography. Deployed as static files from the `website/` folder.

---

## Brand

### Identity
- **Business name:** Cleaning Services by Ashley
- **Taglines:** "More time for what matters" / "A clean home by Ashley makes you feel good"
- **Tone:** Cheerful, helpful, positive, kind, can-do attitude

### Colors (CSS custom properties)
| Variable | Hex | Role |
|---|---|---|
| `--green-dark` | `#6C8040` | Primary — nav, hero background, buttons, headings |
| `--green-light` | `#C8E04E` | Accent — trust bar background, CTA button, highlights |
| `--amber` | `#FFC23E` | Accent — accent lines, promo box, star ratings |
| `--charcoal` | `#404040` | Body text, section titles |
| `--off-white` | `#f9ffe6` | Alternating section backgrounds |
| `--dark-footer` | `#1e2810` | Footer background |

### Typography (Google Fonts)
| Role | Font | Weight |
|---|---|---|
| Headings | Nunito | 900 (Extra Bold) |
| Subheadings | Nunito | 700 (SemiBold) |
| Body | Nunito | 400 (Regular) |
| Nav / labels | Nunito | 700 |

### Logo
- Icon: leaf/house SVG from logos-guide-version-1.png
- Text: "Cleaning Services" (Poppins SemiBold) + "by Ashley" (Great Vibes script)
- Used in nav and footer

---

## Page Structure

Single `index.html` file. All sections on one page with smooth-scroll navigation.

### 1. Navigation Bar
- Sticky at top, white background, `2px solid #C8E04E` bottom border
- Left: Logo (icon + wordmark)
- Right: Smooth-scroll links — Services · How It Works · About · Reviews · Contact
- Far right: "Book a Clean" pill button (`--green-dark` background)
- Mobile: hamburger menu collapsing to full-width dropdown

### 2. Hero Section
- Background: `linear-gradient(135deg, #6C8040, #4a5c2a)`
- Layout: two-column (text left, image right)
- Eyebrow text: "✦ Northwest Chicago Suburbs"
- H1: "Your Home, Spotlessly Clean. Your Time, Yours Again."
- Subtext: "Professional, reliable home cleaning services — done with kindness and a can-do attitude. We care for your home as if it were our own."
- Two CTAs: "Book a Clean →" (lime green pill) + "Get a Free Quote" (white outline pill)
- Trust badges row: ✅ Insured & Bonded · 🌱 Eco-Friendly Products · ⭐ 5-Star Rated
- Right column: hero image placeholder (replace with real photo from logos guide)

### 3. Trust Bar
- Full-width `--green-light` background strip
- 5 stats in a row: ⭐ 5-Star Rated · 🌱 Eco-Friendly Products · ✅ Fully Insured & Bonded · 🏠 100+ Homes Served · ❤️ Family-Friendly Approach

### 4. Services Section
- Background: white
- Section label + title + amber accent line
- 4-column responsive grid (→ 2-col on tablet, 1-col on mobile)
- 8 service cards, each with: icon, title, short description, subtle green border
- Services:
  1. Standard / Regular Cleaning
  2. Deep Cleaning
  3. Move In / Move Out Cleaning
  4. Airbnb / Short-Term Rental Cleaning
  5. Post-Construction Cleaning
  6. Office / Commercial Cleaning
  7. Laundry & Linen Service (add-on)
  8. Window Cleaning (add-on)

### 5. How It Works
- Background: `--off-white`
- Centered header
- 3-step horizontal layout with arrow connectors (→ stacks vertically on mobile)
- Steps: **1. Book Your Clean** → **2. We Come to You** → **3. Enjoy Your Home**
- Each step: numbered circle (`--green-dark`), bold title, description

### 6. About Ashley
- Background: white
- Two-column: photo left, text right
- Photo placeholder (replace with real Ashley photo)
- Section label "Meet Ashley", title "We Care For Your Home Like It's Our Own"
- Brand tagline as blockquote with `--green-light` left border
- 2 paragraphs: personal story + eco/insured credentials
- Value chips row: 🌱 Eco-Friendly · ✅ Insured & Bonded · ❤️ Family-Friendly · ⭐ 5-Star Service

### 7. Testimonials
- Background: `--off-white`
- Centered header
- 3-column grid of review cards (white, subtle box shadow)
- Each card: star rating (amber ★★★★★), italic quote, reviewer name + city
- Placeholder reviews referencing Streamwood, Bartlett, Hanover Park (update with real reviews)

### 8. Service Area
- Background: white
- Title: "Serving the Northwest Chicago Suburbs"
- Pill-chip grid of served cities: Streamwood · Bartlett · Hanover Park · Elgin · Schaumburg · Hoffman Estates · Carol Stream · Bloomingdale
- Note: "Not sure if we cover your area? Just ask!"

### 9. Contact Section
- Background: `--green-dark`
- Two-column layout: form left, contact info right
- **Contact Form** (white card):
  - Fields: First Name, Last Name, Email, Phone, Service Needed (dropdown), Message
  - Submit button: "Send Message →" (dark green pill)
  - Form uses Netlify Forms: `<form name="contact" method="POST" data-netlify="true">` — no backend needed, submissions go to Netlify dashboard
- **Contact Info** (white text on dark green):
  - Phone: (847) 309-9402
  - Email: placeholder (update before launch)
  - Service Area: Northwest Chicago Suburbs
  - Promo box: "$30 OFF your first cleaning" (lime green box)

### 10. Footer
- Background: `#1e2810`
- Left: logo text in `--green-light`
- Center: copyright line
- Right: quick links — Services · About · Contact
- No social media links (Ashley has no social accounts)

---

## Files

```
website/
├── index.html          # Full one-page site
├── style.css           # All custom styles (CSS variables, responsive)
└── script.js           # Smooth scroll, mobile nav toggle, form handling
```

---

## Responsive Breakpoints

| Breakpoint | Behavior |
|---|---|
| `> 768px` | Full desktop layout (two-column hero, 4-col services, 3-col reviews) |
| `≤ 768px` | Tablet: 2-col services, stacked hero, stacked about |
| `≤ 480px` | Mobile: 1-col everything, hamburger nav, vertical how-it-works |

---

## Netlify Deployment

- Deploy from `website/` folder (set publish directory to `website` in Netlify settings)
- Contact form: add `netlify` attribute to `<form>` tag and `data-netlify="true"` for Netlify Forms handling (zero backend needed)
- No build command required (static HTML)

---

## Placeholders to Replace Before Launch

| Item | Location | Action |
|---|---|---|
| Hero image | Hero section right column | Replace with real photo (from logos guide or Ashley's photos) |
| About photo | About section left column | Replace with real photo of Ashley |
| Contact email | Contact info + form action | Update with real business email |
| Testimonials | Reviews section | Replace placeholder reviews with real customer quotes |
| Service area cities | Service Area section | Confirm full list of cities Ashley serves |
