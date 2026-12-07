# Pihu's Petals: Flower Shop Landing Page

A single-page site for a flower shop, built with HTML and CSS. One scroll from a full-height photo hero to the contact block, with the navigation jumping between sections.

**Live demo:** https://pihus-petals.vercel.app

## Sections
- Hero: full-height flower photo under a dark rose overlay, shop name and a short introduction
- About: shop story next to a flowers photo
- Flowers collection: nine flower cards in three sections, each with photo, description, price and a book button
- Bouquets: three ready-made bouquet cards with prices
- Contact: address, phone, opening hours, a directions button, social icons and an embedded Google Map

## Tech stack
- HTML5, one index.html
- CSS3: linear-gradient overlay over a background image, CSS grid with auto-fit and minmax(280px, 1fr) for the card rows, flexbox, hover transitions
- Georgia serif typography, blush pink and cream palette
- No JavaScript, no framework, no build step

## Run it locally
git clone https://github.com/basmala-samir-dev/Pihu-s-Petals.git
cd Pihu-s-Petals

Open index.html in a browser, or serve it with python3 -m http.server 8000 and visit http://localhost:8000

## Project structure
Pihu-s-Petals/
- index.html
- css/style.css
- images/ (flower photos and bouquets)
- README.md

## Known limits
- The "Book Now" and "Order Now" buttons are placeholders (href="#"); wiring them to a real order flow is the next step.
- The map embed uses fixed coordinates rather than the shop's real location.
- The hero "Menu" link points to an id that does not exist on the page.
