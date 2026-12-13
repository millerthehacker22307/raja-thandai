# Raja Thandai — Website, Lucknow

A one-page website for Raja Thandai, the iconic thandai shop in Chowk, Lucknow, serving thandai since 1936, with its masala hand-ground fresh daily.

Address: Gole Darwaza Chowk, opposite Santoshi Mata Mandir, Machchhi Bhavan, Lucknow 226003. Phone: +91 96709 61615. Hours: open daily 9:00 AM – 11:00 PM. Live: https://raja-thandai.vercel.app

## The Problem

An iconic thandai shop with nearly ninety years of history needs a simple online presence that shows what it serves, where it is and when it is open. Without a website, new customers learn about it only by word of mouth or by walking past, and regulars have no single place to check the details.

## Why I Built It

I built this one-page website for Raja Thandai so the shop has a clean, professional home on the web: its signature thandai, its story, its address, phone and hours in one place, in professional English.

## How It Works

The site is a single static page, `index.html`. It opens with a hero carrying the key facts (since 1936, open daily 9:00 AM – 11:00 PM, masala ground fresh daily), then an about section with an Opening Hours card, six menu highlight cards — Signature Thandai, Saffron Thandai, Rose Thandai, Hand-Ground Masala, Dry Fruit Thandai and the Traditional Five-Seed Blend — a photo gallery, and a Visit Us section with address, phone, hours and a Google Maps directions link. An enquiry form opens WhatsApp with a prefilled message. Prices are not listed on the site; visitors are asked to check at the counter for today's prices. The shop is especially popular during Holi.

## Technologies Used

- HTML and CSS in a single page
- Vanilla JavaScript
- No build step and no backend
- Vercel for hosting

## Architecture

The repository holds `index.html`, the complete one-page website, and this README. There is no build step, no server and no database: the files in the repository are exactly the files that are deployed. The theme is rich maroon with saffron and gold accents.

## How to Run It

There is no build step. Open `index.html` in a browser, or serve the folder with any static server:

```bash
npx serve .
```

To deploy, import the repository into Vercel.

## Limitations

- The site is informational only: there is no online ordering or delivery.
- Menu, address and hours are written into the page, so any change needs an edit to `index.html`.
- Prices are not listed on the site.
- There is no content management system.

## What I'd Improve Next

- Add an online ordering or enquiry form for bulk orders.
- Add more photos of the shop and the thandai being made.
- Add a map and directions to the shop.
- Add a way to update the menu and hours without editing the HTML by hand.

## Engineering Decisions

- **A single static page over a framework or CMS:** a thandai shop website needs to load fast and be easy to maintain, so plain HTML/CSS/JS with no build step keeps hosting free and updates simple.
- **An informational site with a WhatsApp enquiry form over an ordering system:** the shop needed a web presence first, so the site focuses on menu, story and visit information, with enquiries handled on WhatsApp rather than a shop that would need payment and delivery handling.
- **Details from public listings over invented information:** the address, phone and hours come from public listings and coverage (Google Places, Justdial, Hindustan Times and the Mahindra Sanatkada Lucknow Festival), so the site shows what can actually be verified — and prices are left out rather than guessed.
