# Nagpur Daily Stays website

A mobile-first booking website for Nagpur Daily Stays: home, stays, a page for each home, a three-step booking checkout, booking confirmation, My trips, About and Contact.

## What's in this folder

```
nagpur-daily-stays/
├── index.html        page structure, header, tab bar and font links
├── css/style.css     all styles: colours, layout, phone breakpoints, animations
├── js/app.js         homes data, pages, calendar, pricing, booking flow, motion
└── img/
    ├── logo-128.webp, logo-400.webp
    ├── rk-*.webp, bhk-*.webp, hub-*.webp   full-size photos (1050px)
    └── t/                                   phone-size thumbnails
```

Pages switch inside `index.html` with links like `#home`, `#stays`, `#stay-happy-1rk`, `#book-happy-3bhk`, `#trips`, `#about` and `#contact`.

## Put it online

It is a static site, so any static host works:

- **Netlify or Vercel:** drag this folder onto the dashboard, then connect the client's domain.
- **Hostinger, GoDaddy or cPanel hosting:** upload the contents of this folder into `public_html`.

Keep the folder structure as it is. To preview on your own computer, open `index.html` in a browser.

## Still placeholder

- Prices for the 3BHK and HomeHub, extra-guest charges, cleaning fees and policies.
- Phone and WhatsApp number (`+91 90000 12345`) and email (`hello@nagpurdailystays.com`). Change `PHONE`, `WA` and `MAIL` near the top of `js/app.js`.
- Prices, photos, captions and home details live in the `D` list in `js/app.js`.
- Colours are the variables at the top of `css/style.css` (`--or` orange, `--sun` yellow, `--gr` green).

## Needed before taking real bookings

The checkout is a working demo: bookings are saved only in the visitor's browser and no money moves. To go live it needs a small backend:

1. **Payments:** Razorpay checkout, with the order created on a server.
2. **Calendar sync with Airbnb:** import each listing's Airbnb iCal link to block dates, and publish an iCal feed of direct bookings for Airbnb to import.
3. **Bookings database** and an admin view for the hosts.
4. **Notifications:** WhatsApp or email to the host and the guest on each booking.

Animations use GSAP 3.12.5 from cdnjs. Fonts come from Google Fonts (Fraunces, Manrope, Mukta).
