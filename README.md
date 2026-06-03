# K-Beauty Fake API Database

GitHub-ready mock JSON database for a Korean beauty ecommerce Flutter/Firebase project.

## What changed

- Replaced generic fashion/electronics demo data with Korean skincare data.
- Kept the existing endpoint folder structure so current frontend routes can keep working.
- Added production-style fields: SKU, slug, brand, category, skin type, skin concern, ingredients, stock status, images, variants, ratings, reviews, orders, payments, admin analytics, and support.
- Uses consistent IDs and references across products, cart, wishlist, orders, admin, and home endpoints.

## Recommended usage

Upload this folder to GitHub and serve it with any static JSON host, GitHub raw URLs, mock server, or local development server.

Main entry file:

```txt
db.json
```

Important folders:

```txt
products/
categories/
home/
cart/
orders/
admin/
auth/
users/
wishlist/
checkout/
payments/
support/
```

## Notes

All image URLs are placeholder CDN paths using `https://cdn.example.com/kbeauty/...`.
Replace these with Firebase Storage, Cloudinary, or GitHub-hosted image URLs when you add real assets.


## Expanded mock data update

This version includes 100 product list items, 100 full product detail JSON files, expanded category product files, product image/review/stock/related files for every product, expanded home sections, admin product lists/details, cart, wishlist, and db.json product data.
