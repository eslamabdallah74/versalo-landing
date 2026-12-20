# Versalo landing page

A one-page landing site for **Versalo**, a fictional Shopify app that translates a store into 30 languages in one click.

Built as a work sample for the ConveyThis practical task (AI Marketing Engineer, PHP / Laravel, Astro), reference H-OLRXBU. Versalo is not a real product and the signup form sends nothing anywhere.

## Files

- `index.html` — the whole page: markup, CSS and JavaScript in one file. No build step, no dependencies, no external requests, no web fonts.
- `og.png` — the 1200x630 Open Graph image referenced by `og:image`.

## Run it locally

Open `index.html` in a browser, or serve the folder:

```
python3 -m http.server 8000
```

then visit http://localhost:8000/.

## What it does

- Headline exactly as briefed: "Sell in 30 languages by Friday".
- Three benefit blocks, a Starter pricing card at $19/month, and a signup form.
- The form validates in the browser: an empty name or a malformed email shows an error next to the field, the error clears as soon as that field is corrected, and a valid submit shows a success panel without reloading the page.
- On a successful signup the page runs exactly `window.dataLayer.push({event: "generate_lead", plan: "starter"})`, once. `window.dataLayer` is initialised first, so the push cannot throw on a page without a tag manager.
- Head: title, meta description, Open Graph title / description / image / url, Twitter card, canonical link, theme colour, inline SVG favicon.
- Responsive down to 390 px with no horizontal scrolling.

## What it does not do

- It does not send the form anywhere, store anything, or set cookies. There is no backend.
- The user's input is written into the success panel with `textContent`, not `innerHTML`, so a name containing markup renders as text.
