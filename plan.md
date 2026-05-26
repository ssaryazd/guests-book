# Grand Lake Pine Cottage — WordPress Website Plan

**Goal:** Modern, clean website optimized for local SEO to capture people searching for cottage rentals in the Grand Lake / Sussex / New Brunswick area. Drive traffic to Airbnb listing for now. Built to scale with direct booking in the future.

**Domain:** grandlakepinecottage.ca  
**Theme:** Avada  
**Stack:** WordPress + Avada + Rank Math SEO + Smash Balloon (Instagram feed)

---

## M1 — Hosting & WordPress Installation

### 1.1 Choose & Set Up Hosting
- [ ] Go to **SiteGround** (siteground.com) — recommended for Canadian `.ca` sites, excellent speed, easy WordPress install
- [ ] Choose the **GrowBig plan** (~$6–10/month) — supports multiple sites, good for future expansion
- [ ] During checkout, enter your domain: `grandlakepinecottage.ca`
- [ ] Point your domain's nameservers to SiteGround (they provide the NS records after signup)

> **⏸ INPUT NEEDED:** Do you already have hosting, or do you need to sign up? Do you want to use SiteGround or do you have a preferred host?

### 1.2 Install WordPress
- [ ] In SiteGround dashboard → **WordPress** → **Install & Manage**
- [ ] Click **Install WordPress** on `grandlakepinecottage.ca`
- [ ] Set admin username and a strong password — save these
- [ ] Log in to your WordPress dashboard at `grandlakepinecottage.ca/wp-admin`

### 1.3 Basic WordPress Settings
- [ ] Settings → General → set Site Title: `Grand Lake Pine Cottage`
- [ ] Tagline: `Lakeside Waterfront Cottage on Grand Lake, New Brunswick`
- [ ] Settings → Permalinks → select **Post name** (e.g. `/about/`)
- [ ] Settings → Reading → set homepage to a static page (do this after M2)
- [ ] Delete default WordPress posts, pages, and plugins (Hello Dolly, Akismet)

---

## M2 — Theme & Design System

### 2.1 Install Avada
- [ ] Download Avada from your ThemeForest/Envato account
- [ ] WordPress dashboard → Appearance → Themes → Add New → Upload Theme → upload the zip file
- [ ] Activate Avada
- [ ] Install the required Avada plugins when prompted (Avada Builder, Avada Core)
- [ ] Do NOT import a demo — we will build clean from scratch

### 2.2 Font Selection

**Recommended pairing (modern + warm + readable):**

| Role | Font | Why |
|------|------|-----|
| Headings | **Playfair Display** | Elegant serif, feels premium and nature-inspired without being rustic |
| Body | **Inter** or **DM Sans** | Clean, highly legible sans-serif — modern standard |

Alternative option if you want a fully sans-serif modern look:
- Headings: **Fraunces** (organic, modern)
- Body: **Inter**

Both are free on Google Fonts and load fast.

> **⏸ INPUT NEEDED:** Do you prefer the serif/sans-serif mix (Playfair + Inter) for a warmer premium feel, or fully sans-serif (Fraunces + Inter) for a more minimal modern look? Or do you have other fonts in mind?

### 2.3 Color Palette

**Recommended palette (nature, water, clean):**

| Role | Color | Hex |
|------|-------|-----|
| Primary | Deep forest green | `#2D4A3E` |
| Accent | Warm sand/beige | `#C8A96E` |
| Background | Off-white | `#F8F6F1` |
| Text | Near-black | `#1A1A1A` |
| Light sections | Soft grey-white | `#EDEAE4` |

This palette evokes the lake, forest, and cottage without feeling rustic or outdated.

> **⏸ INPUT NEEDED:** Do you like this palette? Would you prefer cooler tones (blue/grey lake feel) or warmer tones (wood/earth feel)? Share any references or colors you already love.

### 2.4 Logo
- [ ] Use your existing cottage illustration (the pine tree/cottage icon from your Instagram profile photo) — it's already strong
- [ ] Export a version with the text "Grand Lake Pine Cottage" beside or below the icon
- [ ] Export in PNG with transparent background (for use on both light and dark backgrounds)

> **⏸ INPUT NEEDED:** Do you have the original file for the logo, or do you need help recreating/refining it? Would you like it as icon-only, text-only, or combined?

### 2.5 Global Avada Settings
- [ ] Avada → Theme Options → Typography → set your chosen fonts
- [ ] Avada → Theme Options → Colors → set your palette
- [ ] Avada → Theme Options → Header → choose "v3 - Transparent" style (clean, modern)
- [ ] Set logo in header (upload PNG with transparent background)
- [ ] Set sticky header (so nav stays visible on scroll)
- [ ] Footer: 2-column layout — left: logo + tagline, right: quick links + Instagram icon

---

## M3 — Pages

### 3.1 Create All Pages First
Create these pages in WordPress (Pages → Add New) — titles only, content comes next:
- [ ] Home
- [ ] The Cottage
- [ ] Grand Lake Area
- [ ] Gallery
- [ ] Contact
- [ ] Blog *(for SEO — do not skip)*

Set the homepage: Settings → Reading → Static page → select **Home**

---

### 3.2 Home Page

**Goal:** Immediately communicate what it is, where it is, and how to book. One clear CTA.

**Sections:**
1. **Hero** — full-width photo of the cottage or lake view. Headline: `Your Lakeside Escape on Grand Lake`. Subtext: `Waterfront cottage rental in New Brunswick — wake up to the water every morning.` CTA button: `Book on Airbnb →`
2. **3 Feature Icons** — Lake Access / Fully Equipped / Sleeps [X] guests
3. **Short intro** — 2–3 sentences about the cottage feel, warm and personal
4. **Photo strip** — 4–5 horizontal photos of interior + exterior
5. **Testimonials** — 2–3 pulled from Airbnb reviews
6. **Area highlight** — "Located on Grand Lake, New Brunswick" with a small map embed and 2 sentences about the area
7. **Instagram feed** — latest 6 posts from @grandlakepinecottage (via Smash Balloon plugin)
8. **Final CTA banner** — "Ready to escape?" with Airbnb button

> **⏸ INPUT NEEDED:** How many guests does the cottage sleep? What are the top 3 amenities (e.g. dock, kayaks, fireplace, hot tub)? Do you have professional photos, or are we working with your own photos for now?

---

### 3.3 The Cottage Page

**Goal:** Sell the experience. Answer every question a guest might have.

**Sections:**
1. **Hero photo** — best interior shot
2. **Overview** — bedrooms, bathrooms, guests, key amenities in a clean grid
3. **The Space** — paragraph describing the cottage in a warm, personal voice
4. **Amenities list** — full list in 2–3 columns (kitchen, outdoor, entertainment, etc.)
5. **Floor plan** *(optional — add later)*
6. **Photo gallery** — 8–12 photos in a grid
7. **Availability note** — "Check availability and book on Airbnb" with button (no calendar for now)

> **⏸ INPUT NEEDED:** Full list of amenities? Number of bedrooms/bathrooms? Any unique features worth highlighting (dock, fire pit, kayaks, etc.)?

---

### 3.4 Grand Lake Area Page

**Goal:** SEO goldmine. Target people searching "things to do near Grand Lake NB", "cottage rental Grand Lake". Helps guests visualize the trip.

**Sections:**
1. **Intro** — What is Grand Lake? (largest freshwater lake in NB, etc.)
2. **Getting there** — distance from Fredericton, Moncton, Saint John
3. **Things to do** — fishing, kayaking, hiking, swimming, local towns — with photos
4. **Local eats** — nearby restaurants or markets worth mentioning
5. **Seasonal guide** — Summer (swimming, boating) / Fall (foliage) / Winter (snowshoeing) / Spring (fishing)
6. **Map embed** — Google Maps showing cottage location relative to nearby towns

> **⏸ INPUT NEEDED:** What are your favourite nearby spots, restaurants, or activities you'd recommend to guests? This content will be unique and very valuable for SEO.

---

### 3.5 Gallery Page

**Sections:**
1. **Filterable grid** — tabs: Exterior / Interior / Lake & Outdoors / Sunsets
2. **Lightbox on click** — Avada has this built in
3. **CTA at bottom** — "Love what you see? Book your stay →"

---

### 3.6 Contact Page

**Sections:**
1. **Simple contact form** — Name, Email, Message (use WPForms free plugin)
2. **Response note** — "We typically respond within 24 hours"
3. **Social links** — Instagram + Facebook
4. **Map embed** — general area (do not show exact address publicly)

---

### 3.7 Blog (SEO Engine)

**Goal:** Rank for long-tail searches people make when planning a trip to the area.

**First 5 post ideas:**
1. `Best Things to Do at Grand Lake, New Brunswick` — targets "grand lake nb activities"
2. `Weekend Getaway from Fredericton: Grand Lake Cottage Escape` — targets "weekend getaway fredericton"
3. `Fishing at Grand Lake NB: What You Need to Know` — targets "fishing grand lake new brunswick"
4. `Fall Foliage in New Brunswick: Where to Stay and What to See` — targets seasonal traffic
5. `What to Pack for a Cottage Weekend in New Brunswick` — evergreen content

> **⏸ INPUT NEEDED:** Are you comfortable writing these posts, or would you like help drafting them? We can do one at a time after launch.

---

## M4 — SEO Setup

### 4.1 Install Rank Math
- [ ] Plugins → Add New → search **Rank Math SEO** → Install & Activate
- [ ] Run the setup wizard
- [ ] Connect to Google Search Console (you'll need a Google account)
- [ ] Enable: Local SEO module, Sitemap module, Schema module

### 4.2 Local SEO Settings in Rank Math
- [ ] Rank Math → Titles & Meta → set homepage title: `Grand Lake Pine Cottage | Waterfront Cottage Rental, New Brunswick`
- [ ] Meta description: `Escape to our lakeside waterfront cottage on Grand Lake, New Brunswick. Cozy, fully equipped, and steps from the water. Book your stay on Airbnb.`
- [ ] Rank Math → Local SEO → fill in:
  - Business name: Grand Lake Pine Cottage
  - Type: Vacation Rental
  - Address / region: Grand Lake area, New Brunswick, Canada
  - Phone & email

### 4.3 Schema Markup
- [ ] Rank Math auto-adds schema — verify **LodgingBusiness** schema is applied to homepage
- [ ] Add **FAQ schema** to the cottage page (common guest questions)

### 4.4 Google Business Profile
- [ ] Go to **google.com/business**
- [ ] Create a profile for Grand Lake Pine Cottage
- [ ] Category: Vacation Home Rental
- [ ] Add photos, description, and your website URL
- [ ] This makes you appear in Google Maps searches for the area

> **⏸ INPUT NEEDED:** Do you have a Google Business Profile already, or is this new?

### 4.5 Speed & Technical SEO
- [ ] Install **WP Rocket** (paid, ~$50/yr) OR free alternative **W3 Total Cache**
- [ ] Install **Imagify** or **ShortPixel** to compress all images automatically
- [ ] Run site through **PageSpeed Insights** after launch — target 85+ score

---

## M5 — Plugins List

| Plugin | Purpose | Cost |
|--------|---------|------|
| Rank Math SEO | SEO, schema, sitemap | Free |
| WPForms Lite | Contact form | Free |
| Smash Balloon Instagram Feed | Show Instagram feed on site | Free |
| UpdraftPlus | Backups | Free |
| Wordfence | Security | Free |
| WP Rocket | Speed/caching | $50/yr (optional) |
| Imagify | Image compression | Free tier |

---

## M6 — Launch Checklist

### 6.1 Before Launch
- [ ] All pages have content and photos
- [ ] All pages have SEO titles and meta descriptions set in Rank Math
- [ ] Contact form tested (send a test message)
- [ ] All links work (especially Airbnb button)
- [ ] Site looks correct on mobile (use Chrome DevTools)
- [ ] Favicon set (small version of your logo)
- [ ] Privacy Policy page added (required for .ca sites — WordPress has a generator)

### 6.2 Launch
- [ ] Settings → Reading → uncheck "Discourage search engines" (this is on by default!)
- [ ] Submit sitemap to Google Search Console: `grandlakepinecottage.ca/sitemap_index.xml`
- [ ] Submit sitemap to Bing Webmaster Tools
- [ ] Share the site on your Instagram and Facebook page

### 6.3 After Launch
- [ ] Check Google Search Console weekly for crawl errors
- [ ] Publish first blog post within 2 weeks of launch
- [ ] Publish one blog post per month minimum for SEO growth
- [ ] Add Google Analytics (GA4) to track traffic

---

## Future — M7 (When Ready for Direct Booking)

- Replace Airbnb buttons with **Lodgify** or **Hostfully** (vacation rental booking engines that integrate with Airbnb/VRBO and take direct bookings)
- Add availability calendar
- Add direct payment processing
- Build guest portal (check-in instructions, house rules, local guide)

---

## Quick Reference

| Item | Value |
|------|-------|
| Domain | grandlakepinecottage.ca |
| Theme | Avada |
| Primary font | TBD (pending M2.2 input) |
| Primary color | TBD (pending M2.3 input) |
| SEO plugin | Rank Math |
| Hosting | TBD (pending M1.1 input) |
| Airbnb link | Add your link here |
