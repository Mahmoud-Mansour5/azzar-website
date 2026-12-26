# AZZAR — Bags & Accessories, Mansoura

A one-page storefront for **AZZAR**, a bags and accessories shop in Mansoura, Egypt. Six pieces, prices in EGP, and an order sheet that takes the order straight to the shop.

**Live site:** https://mahmoud-mansour5.github.io/azzar-website/

![AZZAR](preview-azzar.png)

## What it does

- **Product grid** rendered from one `products` array in `index.html`: six pieces, each with a photo, a one-line note and a price.
- **Order sheet**: pick a piece, enter name, phone and address, confirm. The order is pushed to the shop's Telegram chat and the customer sees a confirmation on the page.
- **Cash on delivery**, delivery across Mansoura.
- Arabic labels inside the order sheet, English storefront.
- Instagram: [@azzar.eg](https://instagram.com/azzar.eg/)

## Stack

One `index.html` file: HTML, Tailwind (CDN), vanilla JavaScript, Google Fonts. No build step, no dependencies, no backend.

## Run it locally

```bash
python3 -m http.server 8000
```

Then open http://127.0.0.1:8000.

## Deploy

GitHub Pages, branch `main`, folder `/ (root)`.

## Layout

```
index.html               markup, styles, product data, order logic
assets/logo.png          shop mark
assets/products/1-6.jpg  product photos
```
