# Ashley Cleaning Services Website — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a static one-page website for Cleaning Services by Ashley, deployed to Netlify from the `website/` folder.

**Architecture:** Three files — `index.html` (structure + all 10 sections), `style.css` (CSS custom properties + all layout + responsive breakpoints), `script.js` (smooth scroll + mobile nav toggle). No build step, no framework, no dependencies beyond Google Fonts CDN.

**Tech Stack:** HTML5, CSS3 (custom properties, grid, flexbox), vanilla JS, Google Fonts (Nunito), Netlify Forms

**Spec:** `docs/superpowers/specs/2026-04-30-ashley-cleaning-website-design.md`

---

## File Map

| File | Responsibility |
|---|---|
| `website/index.html` | All markup — nav, 10 sections, footer. Section IDs for smooth-scroll. Netlify form attributes. |
| `website/style.css` | CSS variables, reset, typography, all section styles, responsive breakpoints (768px, 480px) |
| `website/script.js` | Mobile nav toggle, smooth scroll offset for sticky nav |

---

## Task 1: Scaffold — CSS Variables, Reset, Fonts

**Files:**
- Create: `website/index.html`
- Create: `website/style.css`
- Create: `website/script.js`

- [ ] **Step 1: Create `website/index.html`** with document shell, font imports, and section stubs

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="description" content="Professional home cleaning services in the northwest Chicago suburbs. Cleaning Services by Ashley — reliable, eco-friendly, and family-friendly." />
  <title>Cleaning Services by Ashley | Northwest Chicago Suburbs</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Nunito:wght@400;600;700;800;900&family=Great+Vibes&family=Poppins:wght@600&display=swap" rel="stylesheet" />
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <nav id="navbar"><!-- Task 2 --></nav>
  <main>
    <section id="hero"><!-- Task 3 --></section>
    <div id="trust-bar"><!-- Task 4 --></div>
    <section id="services"><!-- Task 4 --></section>
    <section id="how-it-works"><!-- Task 5 --></section>
    <section id="about"><!-- Task 6 --></section>
    <section id="reviews"><!-- Task 7 --></section>
    <section id="area"><!-- Task 7 --></section>
    <section id="contact"><!-- Task 8 --></section>
  </main>
  <footer id="footer"><!-- Task 9 --></footer>
  <script src="script.js"></script>
</body>
</html>
```

- [ ] **Step 2: Create `website/style.css`** with CSS reset, variables, and base typography

```css
/* ===== RESET & BASE ===== */
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
html { scroll-behavior: smooth; }
body {
  font-family: 'Nunito', sans-serif;
  font-weight: 400;
  color: var(--charcoal);
  background: #fff;
  line-height: 1.6;
}
img { max-width: 100%; display: block; }
a { text-decoration: none; }

/* ===== CSS VARIABLES ===== */
:root {
  --green-dark:  #6C8040;
  --green-light: #C8E04E;
  --amber:       #FFC23E;
  --charcoal:    #404040;
  --off-white:   #f9ffe6;
  --dark-footer: #1e2810;
  --white:       #ffffff;

  --section-padding: 72px 40px;
  --container-max: 1100px;
}

/* ===== TYPOGRAPHY ===== */
h1, h2, h3, h4, h5 { font-weight: 900; line-height: 1.2; color: var(--charcoal); }
h1 { font-size: clamp(2rem, 4vw, 2.8rem); }
h2 { font-size: clamp(1.6rem, 3vw, 2.2rem); }
h3 { font-size: 1.1rem; }
h4 { font-size: 0.95rem; }
p  { font-size: 0.95rem; }

/* ===== UTILITIES ===== */
.container { max-width: var(--container-max); margin: 0 auto; }
.section-label {
  font-size: 0.7rem;
  font-weight: 700;
  letter-spacing: 2px;
  text-transform: uppercase;
  color: var(--green-dark);
  margin-bottom: 8px;
}
.accent-line {
  width: 48px;
  height: 4px;
  background: var(--amber);
  border-radius: 2px;
  margin: 12px 0 32px;
}
.accent-line--center { margin: 12px auto 32px; }
.btn-primary {
  display: inline-block;
  background: var(--green-light);
  color: #2a3a10;
  font-weight: 800;
  font-size: 0.9rem;
  padding: 13px 28px;
  border-radius: 30px;
  transition: opacity 0.2s;
}
.btn-primary:hover { opacity: 0.88; }
.btn-outline {
  display: inline-block;
  border: 2px solid rgba(255,255,255,0.65);
  color: #fff;
  font-weight: 600;
  font-size: 0.9rem;
  padding: 11px 26px;
  border-radius: 30px;
  transition: background 0.2s;
}
.btn-outline:hover { background: rgba(255,255,255,0.12); }
```

- [ ] **Step 3: Create `website/script.js`** with empty stubs

```js
// Mobile nav toggle — wired in Task 11
// Smooth scroll offset — wired in Task 11
```

- [ ] **Step 4: Open `website/index.html` in a browser and confirm** the page loads with no console errors, blank white page, Nunito font loaded (visible in DevTools Network tab)

- [ ] **Step 5: Commit**

```bash
git add website/
git commit -m "feat: scaffold html/css/js with brand tokens and typography"
```

---

## Task 2: Navigation Bar

**Files:**
- Modify: `website/index.html` — replace `<nav id="navbar">` stub
- Modify: `website/style.css` — append nav styles

- [ ] **Step 1: Replace the `<nav id="navbar">` stub** in `index.html`

```html
<nav id="navbar">
  <div class="nav-inner container">
    <a href="#hero" class="nav-logo">
      <div class="nav-logo__icon">
        <svg width="22" height="22" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
          <path d="M12 2L2 9h3v11h5v-6h4v6h5V9h3L12 2z" fill="#fff"/>
          <circle cx="17" cy="6" r="3" fill="#C8E04E"/>
          <path d="M15 5c1-2 3-2 4-1" stroke="#fff" stroke-width="0.8" fill="none"/>
        </svg>
      </div>
      <div class="nav-logo__text">
        <span class="nav-logo__top">Cleaning Services</span>
        <span class="nav-logo__script">by Ashley</span>
      </div>
    </a>
    <button class="nav-hamburger" id="navToggle" aria-label="Open menu">
      <span></span><span></span><span></span>
    </button>
    <div class="nav-links" id="navLinks">
      <a href="#services">Services</a>
      <a href="#how-it-works">How It Works</a>
      <a href="#about">About</a>
      <a href="#reviews">Reviews</a>
      <a href="#contact">Contact</a>
      <a href="#contact" class="nav-links__cta">Book a Clean</a>
    </div>
  </div>
</nav>
```

- [ ] **Step 2: Append nav styles** to `style.css`

```css
/* ===== NAV ===== */
#navbar {
  position: sticky;
  top: 0;
  z-index: 100;
  background: var(--white);
  border-bottom: 2px solid var(--green-light);
  box-shadow: 0 2px 8px rgba(0,0,0,0.06);
}
.nav-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 12px 40px;
}
.nav-logo {
  display: flex;
  align-items: center;
  gap: 10px;
  text-decoration: none;
}
.nav-logo__icon {
  width: 40px;
  height: 40px;
  background: var(--green-dark);
  border-radius: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}
.nav-logo__text {
  display: flex;
  flex-direction: column;
  line-height: 1.1;
}
.nav-logo__top {
  font-family: 'Poppins', sans-serif;
  font-weight: 600;
  font-size: 0.8rem;
  color: var(--green-dark);
}
.nav-logo__script {
  font-family: 'Great Vibes', cursive;
  font-size: 1.2rem;
  color: var(--green-dark);
}
.nav-links {
  display: flex;
  align-items: center;
  gap: 28px;
}
.nav-links a {
  font-size: 0.85rem;
  font-weight: 700;
  color: var(--charcoal);
  transition: color 0.2s;
}
.nav-links a:hover { color: var(--green-dark); }
.nav-links__cta {
  background: var(--green-dark) !important;
  color: var(--white) !important;
  padding: 8px 20px;
  border-radius: 20px;
  font-size: 0.8rem !important;
}
.nav-links__cta:hover { opacity: 0.88; }
.nav-hamburger {
  display: none;
  flex-direction: column;
  gap: 5px;
  background: none;
  border: none;
  cursor: pointer;
  padding: 4px;
}
.nav-hamburger span {
  display: block;
  width: 24px;
  height: 2px;
  background: var(--charcoal);
  border-radius: 2px;
  transition: transform 0.3s, opacity 0.3s;
}
```

- [ ] **Step 3: Verify in browser** — nav is sticky, logo renders (Poppins + Great Vibes fonts), links are visible on the right, no layout overflow

- [ ] **Step 4: Commit**

```bash
git add website/index.html website/style.css
git commit -m "feat: add sticky navigation bar with logo and links"
```

---

## Task 3: Hero Section

**Files:**
- Modify: `website/index.html` — replace `<section id="hero">` stub
- Modify: `website/style.css` — append hero styles

- [ ] **Step 1: Replace the `<section id="hero">` stub** in `index.html`

```html
<section id="hero">
  <div class="hero-inner container">
    <div class="hero-text">
      <p class="hero-eyebrow">✦ Northwest Chicago Suburbs</p>
      <h1>Your Home,<br /><span class="hero-highlight">Spotlessly Clean.</span><br />Your Time, Yours Again.</h1>
      <p class="hero-sub">Professional, reliable home cleaning services — done with kindness and a can-do attitude. We care for your home as if it were our own.</p>
      <div class="hero-btns">
        <a href="#contact" class="btn-primary">Book a Clean &rarr;</a>
        <a href="#contact" class="btn-outline">Get a Free Quote</a>
      </div>
      <div class="hero-badges">
        <span class="hero-badge">&#10003; Insured &amp; Bonded</span>
        <span class="hero-badge">&#127807; Eco-Friendly</span>
        <span class="hero-badge">&#11088; 5-Star Rated</span>
      </div>
    </div>
    <div class="hero-image">
      <div class="hero-image__placeholder">
        <span class="hero-image__icon">&#127968;</span>
        <span>Hero photo</span>
        <span class="hero-image__note">Replace with real image</span>
      </div>
    </div>
  </div>
</section>
```

- [ ] **Step 2: Append hero styles** to `style.css`

```css
/* ===== HERO ===== */
#hero {
  background: linear-gradient(135deg, var(--green-dark) 0%, #4a5c2a 100%);
  padding: 72px 40px;
}
.hero-inner {
  display: flex;
  align-items: center;
  gap: 48px;
}
.hero-text { flex: 1; }
.hero-eyebrow {
  font-size: 0.72rem;
  font-weight: 700;
  letter-spacing: 2px;
  text-transform: uppercase;
  color: var(--green-light);
  margin-bottom: 16px;
}
#hero h1 {
  color: var(--white);
  margin-bottom: 18px;
}
.hero-highlight { color: var(--green-light); }
.hero-sub {
  color: rgba(255,255,255,0.82);
  font-size: 1rem;
  max-width: 420px;
  margin-bottom: 28px;
  line-height: 1.75;
}
.hero-btns {
  display: flex;
  gap: 14px;
  flex-wrap: wrap;
  margin-bottom: 28px;
}
.hero-badges {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
}
.hero-badge {
  background: rgba(255,255,255,0.14);
  color: var(--white);
  font-size: 0.75rem;
  font-weight: 700;
  padding: 5px 14px;
  border-radius: 20px;
}
.hero-image { flex: 0 0 300px; }
.hero-image__placeholder {
  background: rgba(255,255,255,0.1);
  border: 2px dashed rgba(255,255,255,0.25);
  border-radius: 18px;
  height: 280px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 8px;
  color: rgba(255,255,255,0.5);
  font-size: 0.8rem;
  text-align: center;
}
.hero-image__icon { font-size: 48px; }
.hero-image__note { font-size: 0.65rem; opacity: 0.6; }
/* When a real image is added, use this class on an <img> tag instead: */
.hero-image img {
  width: 100%;
  height: 280px;
  object-fit: cover;
  border-radius: 18px;
}
```

- [ ] **Step 3: Verify in browser** — dark green gradient hero, white headline with lime green highlight, two buttons side-by-side, three badge pills, image placeholder box on the right

- [ ] **Step 4: Commit**

```bash
git add website/index.html website/style.css
git commit -m "feat: add hero section with headline, CTAs and trust badges"
```

---

## Task 4: Trust Bar + Services Section

**Files:**
- Modify: `website/index.html` — replace trust bar and services stubs
- Modify: `website/style.css` — append trust bar and services styles

- [ ] **Step 1: Replace `<div id="trust-bar">` stub** in `index.html`

```html
<div id="trust-bar">
  <div class="trust-inner container">
    <div class="trust-item"><span>&#11088;</span> 5-Star Rated</div>
    <div class="trust-item"><span>&#127807;</span> Eco-Friendly Products</div>
    <div class="trust-item"><span>&#10003;</span> Fully Insured &amp; Bonded</div>
    <div class="trust-item"><span>&#127968;</span> 100+ Homes Served</div>
    <div class="trust-item"><span>&#10084;</span> Family-Friendly Approach</div>
  </div>
</div>
```

- [ ] **Step 2: Replace `<section id="services">` stub** in `index.html`

```html
<section id="services">
  <div class="container">
    <p class="section-label">What We Offer</p>
    <h2>Cleaning Services For Every Need</h2>
    <p class="section-sub">From regular upkeep to one-time deep cleans — we handle it all so you can focus on what matters most.</p>
    <div class="accent-line"></div>
    <div class="services-grid">
      <div class="service-card">
        <div class="service-card__icon">&#127968;</div>
        <h4>Standard Cleaning</h4>
        <p>Weekly, bi-weekly, or monthly recurring service tailored to your home.</p>
      </div>
      <div class="service-card">
        <div class="service-card__icon">&#10024;</div>
        <h4>Deep Cleaning</h4>
        <p>Top-to-bottom intensive clean — baseboards, inside appliances, and more.</p>
      </div>
      <div class="service-card">
        <div class="service-card__icon">&#128230;</div>
        <h4>Move In / Move Out</h4>
        <p>Full clean for vacant homes before or after a move. Spotless &amp; stress-free.</p>
      </div>
      <div class="service-card">
        <div class="service-card__icon">&#128718;</div>
        <h4>Airbnb Cleaning</h4>
        <p>Fast, reliable turnaround cleaning between guest stays.</p>
      </div>
      <div class="service-card">
        <div class="service-card__icon">&#128296;</div>
        <h4>Post-Construction</h4>
        <p>Dust, debris, and residue removal after renovations or construction.</p>
      </div>
      <div class="service-card">
        <div class="service-card__icon">&#127970;</div>
        <h4>Office / Commercial</h4>
        <p>Cleaning services for small businesses and office spaces.</p>
      </div>
      <div class="service-card">
        <div class="service-card__icon">&#129514;</div>
        <h4>Laundry &amp; Linen</h4>
        <p>Washing, drying, and folding add-on with any service.</p>
      </div>
      <div class="service-card">
        <div class="service-card__icon">&#129695;</div>
        <h4>Window Cleaning</h4>
        <p>Interior window washing add-on for a crystal-clear finish.</p>
      </div>
    </div>
  </div>
</section>
```

- [ ] **Step 3: Append trust bar and services styles** to `style.css`

```css
/* ===== TRUST BAR ===== */
#trust-bar {
  background: var(--green-light);
  padding: 16px 40px;
}
.trust-inner {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 36px;
  flex-wrap: wrap;
}
.trust-item {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 0.8rem;
  font-weight: 800;
  color: #2a3a10;
}

/* ===== SERVICES ===== */
#services {
  padding: var(--section-padding);
  background: var(--white);
}
.section-sub {
  font-size: 0.95rem;
  color: #666;
  max-width: 540px;
  margin-top: 8px;
}
.services-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 18px;
  margin-top: 8px;
}
.service-card {
  border: 1.5px solid #e5efd6;
  border-radius: 14px;
  padding: 22px 16px;
  text-align: center;
  transition: border-color 0.2s, box-shadow 0.2s;
  background: var(--white);
}
.service-card:hover {
  border-color: var(--green-light);
  box-shadow: 0 4px 16px rgba(108,128,64,0.12);
}
.service-card__icon {
  font-size: 2rem;
  margin-bottom: 10px;
  display: block;
}
.service-card h4 {
  color: var(--charcoal);
  margin-bottom: 8px;
  font-size: 0.9rem;
}
.service-card p {
  font-size: 0.8rem;
  color: #888;
  line-height: 1.6;
}
```

- [ ] **Step 4: Verify in browser** — lime green trust bar with 5 items, services section with 4-column grid of 8 cards

- [ ] **Step 5: Commit**

```bash
git add website/index.html website/style.css
git commit -m "feat: add trust bar and 8-service card grid"
```

---

## Task 5: How It Works Section

**Files:**
- Modify: `website/index.html` — replace `<section id="how-it-works">` stub
- Modify: `website/style.css` — append how-it-works styles

- [ ] **Step 1: Replace `<section id="how-it-works">` stub** in `index.html`

```html
<section id="how-it-works">
  <div class="container">
    <p class="section-label" style="text-align:center;">Simple Process</p>
    <h2 style="text-align:center;">How It Works</h2>
    <div class="accent-line accent-line--center"></div>
    <div class="steps">
      <div class="step">
        <div class="step__num">1</div>
        <h4>Book Your Clean</h4>
        <p>Fill out our quick contact form or give us a call. Tell us your home size and needs — we'll handle the rest.</p>
      </div>
      <div class="step__arrow" aria-hidden="true">&rarr;</div>
      <div class="step">
        <div class="step__num">2</div>
        <h4>We Come to You</h4>
        <p>Ashley and her team arrive on time with all supplies. We clean thoroughly, carefully, and with a smile.</p>
      </div>
      <div class="step__arrow" aria-hidden="true">&rarr;</div>
      <div class="step">
        <div class="step__num">3</div>
        <h4>Enjoy Your Home</h4>
        <p>Come home to a spotless, fresh space. Spend your time on what matters — we've got the cleaning handled.</p>
      </div>
    </div>
  </div>
</section>
```

- [ ] **Step 2: Append how-it-works styles** to `style.css`

```css
/* ===== HOW IT WORKS ===== */
#how-it-works {
  padding: var(--section-padding);
  background: var(--off-white);
}
.steps {
  display: flex;
  align-items: flex-start;
  justify-content: center;
  gap: 0;
}
.step {
  flex: 1;
  max-width: 260px;
  text-align: center;
  padding: 0 20px;
}
.step__arrow {
  font-size: 1.6rem;
  color: var(--green-light);
  padding-top: 18px;
  flex-shrink: 0;
}
.step__num {
  width: 60px;
  height: 60px;
  background: var(--green-dark);
  color: var(--white);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.5rem;
  font-weight: 900;
  margin: 0 auto 18px;
}
.step h4 {
  font-size: 1rem;
  color: var(--charcoal);
  margin-bottom: 10px;
}
.step p {
  font-size: 0.85rem;
  color: #666;
  line-height: 1.7;
}
```

- [ ] **Step 3: Verify in browser** — off-white background, 3 steps with dark green numbered circles connected by arrow glyphs

- [ ] **Step 4: Commit**

```bash
git add website/index.html website/style.css
git commit -m "feat: add how it works 3-step section"
```

---

## Task 6: About Ashley Section

**Files:**
- Modify: `website/index.html` — replace `<section id="about">` stub
- Modify: `website/style.css` — append about styles

- [ ] **Step 1: Replace `<section id="about">` stub** in `index.html`

```html
<section id="about">
  <div class="about-inner container">
    <div class="about-image">
      <div class="about-image__placeholder">
        <span class="about-image__icon">&#128100;</span>
        <span>Photo of Ashley</span>
        <span class="about-image__note">Replace with real photo</span>
      </div>
      <!-- When ready, replace placeholder div above with: -->
      <!-- <img src="images/ashley.jpg" alt="Ashley, owner of Cleaning Services by Ashley" /> -->
    </div>
    <div class="about-text">
      <p class="section-label">Meet Ashley</p>
      <h2>We Care For Your Home<br />Like It&rsquo;s Our Own</h2>
      <div class="accent-line"></div>
      <blockquote class="about-quote">&ldquo;A clean home by Ashley makes you feel good.&rdquo;</blockquote>
      <p>Hi, I&rsquo;m Ashley! I started Cleaning Services by Ashley because I believe everyone deserves to come home to a clean, welcoming space — without the stress. With a positive attitude and a friendly touch, I work hard to leave every home fresh and spotless.</p>
      <p>My team is pre-screened, fully insured, and trained to care for your home with the same attention to detail I&rsquo;d give my own. We use eco-friendly products that are safe for kids, pets, and the planet.</p>
      <div class="about-chips">
        <span class="about-chip">&#127807; Eco-Friendly</span>
        <span class="about-chip">&#10003; Insured &amp; Bonded</span>
        <span class="about-chip">&#10084; Family-Friendly</span>
        <span class="about-chip">&#11088; 5-Star Service</span>
      </div>
    </div>
  </div>
</section>
```

- [ ] **Step 2: Append about styles** to `style.css`

```css
/* ===== ABOUT ===== */
#about {
  padding: var(--section-padding);
  background: var(--white);
}
.about-inner {
  display: flex;
  align-items: center;
  gap: 56px;
}
.about-image { flex: 0 0 260px; }
.about-image__placeholder {
  height: 320px;
  background: var(--off-white);
  border: 2px dashed #c8e0a0;
  border-radius: 18px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 8px;
  color: #aaa;
  font-size: 0.8rem;
  text-align: center;
}
.about-image__icon { font-size: 52px; }
.about-image__note { font-size: 0.65rem; opacity: 0.7; }
.about-image img {
  width: 100%;
  height: 320px;
  object-fit: cover;
  border-radius: 18px;
}
.about-text { flex: 1; }
.about-quote {
  font-size: 1.05rem;
  font-style: italic;
  color: var(--green-dark);
  border-left: 4px solid var(--green-light);
  padding-left: 18px;
  margin-bottom: 20px;
  line-height: 1.75;
}
.about-text p {
  color: #555;
  line-height: 1.85;
  margin-bottom: 16px;
}
.about-chips {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin-top: 22px;
}
.about-chip {
  background: var(--off-white);
  border: 1.5px solid var(--green-light);
  color: var(--green-dark);
  font-size: 0.78rem;
  font-weight: 700;
  padding: 6px 16px;
  border-radius: 20px;
}
```

- [ ] **Step 3: Verify in browser** — two-column layout, photo placeholder on left, text with green blockquote on right, value chips below

- [ ] **Step 4: Commit**

```bash
git add website/index.html website/style.css
git commit -m "feat: add about ashley section with bio and value chips"
```

---

## Task 7: Testimonials + Service Area Sections

**Files:**
- Modify: `website/index.html` — replace testimonials and service area stubs
- Modify: `website/style.css` — append testimonials and service area styles

- [ ] **Step 1: Replace `<section id="reviews">` stub** in `index.html`

```html
<section id="reviews">
  <div class="container">
    <p class="section-label" style="text-align:center;">Happy Clients</p>
    <h2 style="text-align:center;">What Our Customers Say</h2>
    <div class="accent-line accent-line--center"></div>
    <div class="reviews-grid">
      <div class="review-card">
        <div class="review-stars">&#9733;&#9733;&#9733;&#9733;&#9733;</div>
        <p>&ldquo;I&rsquo;ve never seen my kitchen so clean! Ashley is thorough, friendly, and always on time. I won&rsquo;t use anyone else.&rdquo;</p>
        <div class="reviewer">— Sarah M., Streamwood</div>
      </div>
      <div class="review-card">
        <div class="review-stars">&#9733;&#9733;&#9733;&#9733;&#9733;</div>
        <p>&ldquo;We hired Ashley for a move-out clean and she exceeded every expectation. Our landlord was blown away. Highly recommend!&rdquo;</p>
        <div class="reviewer">— James &amp; Linda K., Bartlett</div>
      </div>
      <div class="review-card">
        <div class="review-stars">&#9733;&#9733;&#9733;&#9733;&#9733;</div>
        <p>&ldquo;Reliable, professional, and leaves our home smelling amazing. Such a relief to come home every other Friday to a spotless house.&rdquo;</p>
        <div class="reviewer">— Maria T., Hanover Park</div>
      </div>
    </div>
  </div>
</section>
```

- [ ] **Step 2: Replace `<section id="area">` stub** in `index.html`

```html
<section id="area">
  <div class="container">
    <p class="section-label">Where We Work</p>
    <h2>Serving the Northwest<br />Chicago Suburbs</h2>
    <p class="section-sub">We proudly serve homes and businesses across these communities:</p>
    <div class="accent-line"></div>
    <div class="area-chips">
      <span class="area-chip">&#128205; Streamwood, IL</span>
      <span class="area-chip">&#128205; Bartlett, IL</span>
      <span class="area-chip">&#128205; Hanover Park, IL</span>
      <span class="area-chip">&#128205; Elgin, IL</span>
      <span class="area-chip">&#128205; Schaumburg, IL</span>
      <span class="area-chip">&#128205; Hoffman Estates, IL</span>
      <span class="area-chip">&#128205; Carol Stream, IL</span>
      <span class="area-chip">&#128205; Bloomingdale, IL</span>
    </div>
    <p class="area-note">Not sure if we cover your area? <strong>Just ask!</strong> We&rsquo;re always expanding.</p>
  </div>
</section>
```

- [ ] **Step 3: Append testimonials and service area styles** to `style.css`

```css
/* ===== TESTIMONIALS ===== */
#reviews {
  padding: var(--section-padding);
  background: var(--off-white);
}
.reviews-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 22px;
}
.review-card {
  background: var(--white);
  border-radius: 14px;
  padding: 24px 20px;
  box-shadow: 0 2px 14px rgba(0,0,0,0.07);
}
.review-stars {
  color: var(--amber);
  font-size: 1rem;
  letter-spacing: 2px;
  margin-bottom: 12px;
}
.review-card p {
  font-size: 0.88rem;
  color: #555;
  font-style: italic;
  line-height: 1.75;
  margin-bottom: 14px;
}
.reviewer {
  font-size: 0.78rem;
  font-weight: 800;
  color: var(--green-dark);
}

/* ===== SERVICE AREA ===== */
#area {
  padding: var(--section-padding);
  background: var(--white);
}
.area-chips {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin-bottom: 24px;
}
.area-chip {
  background: var(--off-white);
  border: 1.5px solid var(--green-light);
  color: var(--green-dark);
  font-size: 0.85rem;
  font-weight: 700;
  padding: 8px 18px;
  border-radius: 24px;
}
.area-note {
  font-size: 0.9rem;
  color: #666;
}
.area-note strong { color: var(--green-dark); }
```

- [ ] **Step 4: Verify in browser** — 3-column review cards with amber stars, service area section with pill chips for all 8 cities

- [ ] **Step 5: Commit**

```bash
git add website/index.html website/style.css
git commit -m "feat: add testimonials and service area sections"
```

---

## Task 8: Contact Section

**Files:**
- Modify: `website/index.html` — replace `<section id="contact">` stub
- Modify: `website/style.css` — append contact styles

- [ ] **Step 1: Replace `<section id="contact">` stub** in `index.html`

```html
<section id="contact">
  <div class="container">
    <p class="section-label">Get In Touch</p>
    <h2 style="color:#fff;">Ready for a Cleaner Home?</h2>
    <div class="accent-line"></div>
    <div class="contact-grid">

      <div class="contact-form-card">
        <h3>Request a Free Quote</h3>
        <form name="contact" method="POST" data-netlify="true" data-netlify-honeypot="bot-field">
          <input type="hidden" name="form-name" value="contact" />
          <p class="visually-hidden"><label>Don&rsquo;t fill this out: <input name="bot-field" /></label></p>
          <div class="form-row">
            <div class="form-field">
              <label for="first-name">First Name</label>
              <input type="text" id="first-name" name="first-name" placeholder="Jane" required />
            </div>
            <div class="form-field">
              <label for="last-name">Last Name</label>
              <input type="text" id="last-name" name="last-name" placeholder="Smith" required />
            </div>
          </div>
          <div class="form-row">
            <div class="form-field">
              <label for="email">Email</label>
              <input type="email" id="email" name="email" placeholder="jane@email.com" required />
            </div>
            <div class="form-field">
              <label for="phone">Phone</label>
              <input type="tel" id="phone" name="phone" placeholder="(847) 000-0000" />
            </div>
          </div>
          <div class="form-field">
            <label for="service">Service Needed</label>
            <select id="service" name="service">
              <option value="">Select a service...</option>
              <option>Standard / Regular Cleaning</option>
              <option>Deep Cleaning</option>
              <option>Move In / Move Out</option>
              <option>Airbnb Cleaning</option>
              <option>Post-Construction Cleaning</option>
              <option>Office / Commercial Cleaning</option>
              <option>Other</option>
            </select>
          </div>
          <div class="form-field">
            <label for="message">Message</label>
            <textarea id="message" name="message" placeholder="Tell us about your home and any special requests..."></textarea>
          </div>
          <button type="submit" class="form-submit">Send Message &rarr;</button>
        </form>
      </div>

      <div class="contact-info">
        <h3>Let&rsquo;s Talk</h3>
        <p class="contact-info__tagline">We&rsquo;d love to hear from you! Reach out by phone or fill out the form — we&rsquo;ll get back to you within 24 hours.</p>
        <div class="info-item">
          <div class="info-icon">&#128222;</div>
          <div>
            <div class="info-label">Phone</div>
            <a href="tel:+18473099402" class="info-value">(847) 309-9402</a>
          </div>
        </div>
        <div class="info-item">
          <div class="info-icon">&#9993;</div>
          <div>
            <div class="info-label">Email</div>
            <div class="info-value">hello@cleaningbyashley.com</div>
          </div>
        </div>
        <div class="info-item">
          <div class="info-icon">&#128205;</div>
          <div>
            <div class="info-label">Service Area</div>
            <div class="info-value">Northwest Chicago Suburbs</div>
          </div>
        </div>
        <div class="promo-box">
          <p>&#127881; First-time client special:</p>
          <div class="promo-box__offer">$30 OFF</div>
          <p class="promo-box__note">your first cleaning — mention this when you book!</p>
        </div>
      </div>

    </div>
  </div>
</section>
```

- [ ] **Step 2: Append contact styles** to `style.css`

```css
/* ===== CONTACT ===== */
#contact {
  padding: var(--section-padding);
  background: var(--green-dark);
}
#contact .section-label { color: var(--green-light); }
#contact .accent-line { background: var(--amber); }
.contact-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 48px;
  align-items: start;
}
.contact-form-card {
  background: var(--white);
  border-radius: 18px;
  padding: 32px;
}
.contact-form-card h3 {
  font-size: 1.1rem;
  color: var(--green-dark);
  margin-bottom: 22px;
}
.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 14px;
  margin-bottom: 14px;
}
.form-field {
  display: flex;
  flex-direction: column;
  gap: 5px;
  margin-bottom: 14px;
}
.form-field label {
  font-size: 0.7rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  color: #777;
}
.form-field input,
.form-field select,
.form-field textarea {
  border: 1.5px solid #ddd;
  border-radius: 8px;
  padding: 10px 14px;
  font-size: 0.88rem;
  font-family: 'Nunito', sans-serif;
  color: var(--charcoal);
  background: #fafafa;
  transition: border-color 0.2s;
}
.form-field input:focus,
.form-field select:focus,
.form-field textarea:focus {
  outline: none;
  border-color: var(--green-light);
}
.form-field textarea {
  height: 100px;
  resize: vertical;
}
.form-submit {
  width: 100%;
  background: var(--green-dark);
  color: var(--white);
  border: none;
  padding: 14px;
  border-radius: 28px;
  font-size: 0.95rem;
  font-weight: 800;
  font-family: 'Nunito', sans-serif;
  cursor: pointer;
  margin-top: 6px;
  transition: opacity 0.2s;
}
.form-submit:hover { opacity: 0.88; }
.visually-hidden {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
  clip: rect(0,0,0,0);
  white-space: nowrap;
}
.contact-info { color: var(--white); }
.contact-info h3 {
  color: var(--white);
  font-size: 1.4rem;
  margin-bottom: 12px;
}
.contact-info__tagline {
  color: rgba(255,255,255,0.75);
  font-size: 0.9rem;
  margin-bottom: 28px;
  line-height: 1.7;
}
.info-item {
  display: flex;
  align-items: center;
  gap: 14px;
  margin-bottom: 20px;
}
.info-icon {
  width: 44px;
  height: 44px;
  background: rgba(255,255,255,0.14);
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.2rem;
  flex-shrink: 0;
}
.info-label {
  font-size: 0.68rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 1px;
  color: rgba(255,255,255,0.55);
  margin-bottom: 3px;
}
.info-value {
  font-size: 1rem;
  font-weight: 700;
  color: var(--white);
}
a.info-value { text-decoration: none; }
a.info-value:hover { text-decoration: underline; }
.promo-box {
  background: var(--green-light);
  border-radius: 14px;
  padding: 20px 22px;
  margin-top: 28px;
}
.promo-box p {
  font-size: 0.8rem;
  font-weight: 700;
  color: #2a3a10;
}
.promo-box__offer {
  font-size: 2.2rem;
  font-weight: 900;
  color: var(--green-dark);
  line-height: 1.1;
  margin: 4px 0;
}
.promo-box__note {
  font-size: 0.78rem;
  color: #2a3a10;
  margin-top: 4px !important;
}
```

- [ ] **Step 3: Verify in browser** — dark green section, white form card on left with all fields, contact info + $30 promo box on right

- [ ] **Step 4: Commit**

```bash
git add website/index.html website/style.css
git commit -m "feat: add contact section with netlify form and contact info"
```

---

## Task 9: Footer

**Files:**
- Modify: `website/index.html` — replace `<footer id="footer">` stub
- Modify: `website/style.css` — append footer styles

- [ ] **Step 1: Replace `<footer id="footer">` stub** in `index.html`

```html
<footer id="footer">
  <div class="footer-inner container">
    <div class="footer-logo">
      <span class="footer-logo__icon">&#127807;</span>
      <span class="footer-logo__text">Cleaning Services by Ashley</span>
    </div>
    <p class="footer-copy">&copy; 2025 Cleaning Services by Ashley &middot; Northwest Chicago Suburbs &middot; All rights reserved</p>
    <nav class="footer-links">
      <a href="#services">Services</a>
      <a href="#about">About</a>
      <a href="#contact">Contact</a>
    </nav>
  </div>
</footer>
```

- [ ] **Step 2: Append footer styles** to `style.css`

```css
/* ===== FOOTER ===== */
#footer {
  background: var(--dark-footer);
  padding: 28px 40px;
}
.footer-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 16px;
}
.footer-logo {
  display: flex;
  align-items: center;
  gap: 8px;
}
.footer-logo__icon { font-size: 1.2rem; }
.footer-logo__text {
  font-size: 0.9rem;
  font-weight: 800;
  color: var(--green-light);
}
.footer-copy {
  font-size: 0.72rem;
  color: rgba(255,255,255,0.35);
}
.footer-links {
  display: flex;
  gap: 22px;
}
.footer-links a {
  font-size: 0.78rem;
  font-weight: 700;
  color: rgba(255,255,255,0.45);
  transition: color 0.2s;
}
.footer-links a:hover { color: var(--green-light); }
```

- [ ] **Step 3: Verify in browser** — dark footer with logo, centered copyright, quick links on right

- [ ] **Step 4: Commit**

```bash
git add website/index.html website/style.css
git commit -m "feat: add footer with logo and quick links"
```

---

## Task 10: Responsive CSS

**Files:**
- Modify: `website/style.css` — append media queries at the bottom

- [ ] **Step 1: Append all responsive breakpoints** to the bottom of `style.css`

```css
/* ===== RESPONSIVE ===== */

/* --- Tablet: ≤ 900px --- */
@media (max-width: 900px) {
  :root { --section-padding: 56px 24px; }

  .nav-inner { padding: 12px 24px; }

  .hero-inner { flex-direction: column; gap: 32px; }
  .hero-image { flex: unset; width: 100%; max-width: 420px; }

  .services-grid { grid-template-columns: repeat(2, 1fr); }

  .about-inner { flex-direction: column; gap: 32px; }
  .about-image { flex: unset; width: 100%; max-width: 320px; }
  .about-image__placeholder { height: 220px; }

  .contact-grid { grid-template-columns: 1fr; gap: 32px; }

  .footer-inner { flex-direction: column; text-align: center; }
  .footer-links { justify-content: center; }
}

/* --- Mobile: ≤ 540px --- */
@media (max-width: 540px) {
  :root { --section-padding: 44px 18px; }

  .nav-inner { padding: 10px 18px; }
  .nav-hamburger { display: flex; }
  .nav-links {
    display: none;
    position: absolute;
    top: 64px;
    left: 0;
    right: 0;
    background: var(--white);
    flex-direction: column;
    gap: 0;
    padding: 8px 0 16px;
    border-bottom: 2px solid var(--green-light);
    box-shadow: 0 4px 12px rgba(0,0,0,0.1);
    z-index: 99;
  }
  .nav-links.is-open { display: flex; }
  .nav-links a {
    padding: 12px 24px;
    font-size: 0.9rem;
    width: 100%;
  }
  .nav-links__cta {
    margin: 8px 24px 0;
    width: calc(100% - 48px);
    text-align: center;
    border-radius: 20px !important;
  }

  #hero { padding: 48px 18px; }
  .hero-btns { flex-direction: column; align-items: flex-start; }
  .hero-image { display: none; }

  #trust-bar { padding: 14px 18px; }
  .trust-inner { gap: 14px; justify-content: flex-start; }

  .services-grid { grid-template-columns: 1fr; }

  .steps {
    flex-direction: column;
    align-items: center;
    gap: 8px;
  }
  .step__arrow { transform: rotate(90deg); }
  .step { max-width: 100%; }

  .reviews-grid { grid-template-columns: 1fr; }

  .form-row { grid-template-columns: 1fr; gap: 0; }

  #footer { padding: 24px 18px; }
}
```

- [ ] **Step 2: Test at 900px viewport** in browser DevTools — hero stacks vertically, services go to 2 columns, contact stacks

- [ ] **Step 3: Test at 480px viewport** in browser DevTools — hamburger visible, all sections single-column, hero image hidden, steps vertical

- [ ] **Step 4: Commit**

```bash
git add website/style.css
git commit -m "feat: add responsive breakpoints for tablet and mobile"
```

---

## Task 11: JavaScript — Mobile Nav + Smooth Scroll

**Files:**
- Modify: `website/script.js` — replace stub with full implementation

- [ ] **Step 1: Replace `script.js` stub** with full implementation

```js
(function () {
  'use strict';

  // Mobile nav toggle
  var toggle = document.getElementById('navToggle');
  var navLinks = document.getElementById('navLinks');

  if (toggle && navLinks) {
    toggle.addEventListener('click', function () {
      var isOpen = navLinks.classList.toggle('is-open');
      toggle.setAttribute('aria-expanded', isOpen);
    });

    // Close nav when a link is clicked
    navLinks.querySelectorAll('a').forEach(function (link) {
      link.addEventListener('click', function () {
        navLinks.classList.remove('is-open');
        toggle.setAttribute('aria-expanded', 'false');
      });
    });
  }

  // Smooth scroll with sticky nav offset
  document.querySelectorAll('a[href^="#"]').forEach(function (anchor) {
    anchor.addEventListener('click', function (e) {
      var targetId = this.getAttribute('href');
      if (targetId === '#') return;
      var target = document.querySelector(targetId);
      if (!target) return;
      e.preventDefault();
      var navbar = document.getElementById('navbar');
      var offset = navbar ? navbar.offsetHeight + 8 : 0;
      var top = target.getBoundingClientRect().top + window.pageYOffset - offset;
      window.scrollTo({ top: top, behavior: 'smooth' });
    });
  });

})();
```

- [ ] **Step 2: Test mobile nav** — at 480px viewport, click hamburger, confirm nav opens/closes, click a link, confirm nav closes and page scrolls to section

- [ ] **Step 3: Test smooth scroll on desktop** — click each nav link, confirm page scrolls smoothly to the correct section with the sticky nav not covering the section heading

- [ ] **Step 4: Commit**

```bash
git add website/script.js
git commit -m "feat: add mobile nav toggle and smooth scroll with nav offset"
```

---

## Task 12: Netlify Config

**Files:**
- Create: `website/netlify.toml`

- [ ] **Step 1: Create `website/netlify.toml`** to configure publish directory and form handling

```toml
[build]
  publish = "."

[[headers]]
  for = "/*"
  [headers.values]
    X-Frame-Options = "DENY"
    X-Content-Type-Options = "nosniff"
    Referrer-Policy = "strict-origin-when-cross-origin"
```

> **Note:** In Netlify dashboard, set the **Publish directory** to `website`. The `netlify.toml` here sets `publish = "."` relative to the `website/` folder (Netlify uses the folder you point it at as root). Netlify Forms activates automatically when it detects `data-netlify="true"` on a form during the first deploy.

- [ ] **Step 2: Final full-page review in browser** — scroll the entire page, check:
  - All 10 sections present and styled
  - No broken layouts or overflowing content
  - All section anchor IDs match nav links (`#services`, `#how-it-works`, `#about`, `#reviews`, `#area`, `#contact`)
  - Phone number is clickable (`tel:` link)
  - Form fields are all labeled and functional
  - `$30 OFF` promo box visible in contact section

- [ ] **Step 3: Commit**

```bash
git add website/netlify.toml
git commit -m "feat: add netlify config with security headers"
```

---

## Placeholders to Swap Before Launch

These require real content from Ashley — the site works and deploys without them, just with placeholders:

| What | Where in `index.html` | How to replace |
|---|---|---|
| Hero photo | `.hero-image__placeholder` div | Replace div with `<img src="images/ashley-hero.jpg" alt="Clean home interior">` |
| About photo | `.about-image__placeholder` div | Replace div with `<img src="images/ashley-portrait.jpg" alt="Ashley, owner">` |
| Contact email | `.info-value` email div + form `action` | Update to real business email address |
| Testimonials | 3 `.review-card` blocks | Replace placeholder quotes with real customer reviews |
| Service cities | `.area-chips` | Add/remove cities as needed |

---

## Deployment Steps (Netlify)

1. Push `website/` folder to a GitHub repo (or drag-drop the folder to Netlify)
2. In Netlify: **Site settings → Build & deploy → Publish directory** = `website`
3. No build command needed
4. After first deploy, go to **Forms** tab in Netlify dashboard to see contact form submissions
