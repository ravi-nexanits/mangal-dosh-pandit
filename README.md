# Mangal Kaal Sarp Dosh Ujjain — Website

Website for **Acharya Brajesh Vyas Ji**, offering traditional Vedic pujas in Ujjain: Mangal Kaal Sarp Dosh Nivaran, Mangal Bhat Puja, Rudrabhishek, and Vedic puja & anushthan.

**Designed & developed by Nexan Tech.**

Live site: https://mangalkaalsarpdoshujjain.com/

## Overview

- A single-page static site: everything is in `index.html` (HTML, CSS and JavaScript), with images in `images/`. No build step and no dependencies.
- Pages switch using `#` links (`#about`, `#contact`, `#privacy-policy` and so on), handled by a small router in the main script.
- Bookings run through **Call** and **WhatsApp** buttons, plus an enquiry form that opens a pre-filled WhatsApp message. The site takes no payments.
- Language menu for English, Hindi, Marathi, Gujarati, Bengali and Telugu (menu labels are built in; page text is translated by Google Translate).
- Policy pages: Privacy Policy, Refund & Cancellation, Terms & Conditions, Disclaimer.
- Analytics: Google Analytics 4 (`G-9M7MVF50P6`) with conversion and engagement events. See [TRACKING.md](TRACKING.md).

## Running locally

Open `index.html` in a browser, or serve the folder with any static server.

## Deploying

Upload `index.html` and the `images/` folder to any static host (shared hosting, Netlify, Vercel, GitHub Pages, Cloudflare Pages). Keep the folder structure as it is.

## Ownership

Code © 2026 Nexan Tech. All rights reserved. Content, photographs and brand assets belong to Acharya Brajesh Vyas Ji / Mangal Kaal Sarp Dosh Ujjain. See [LICENSE](LICENSE).
