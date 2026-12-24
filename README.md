# Fitting Note

Concept demo: a Shopify size/fit returns reducer for clothing stores. All figures simulated; no real store data or proof claims.

## Features
- 4-question size recommender quiz with recommendation, fit confidence, and plain-language reasoning
- Saved fit profile (browser localStorage) that marks the recommended row across 4 product size tables (jeans, shirt, dress, shoe)
- Exchange-first returns flow: reason → suggested size → replacement ships first → return original, with a working step walkthrough
- Return-rate calculator: orders, return rate, order value, and prevented/exchanged share sliders with stated assumptions (70% size-related, $12 per return)
- Concept pricing section

## Design
Denim blue / ecru / rust with a tailor's measuring-tape strip, dashed stitch borders, and Fraunces + Archivo type. Single-file HTML, inline CSS/JS, Google Fonts only, no external images. Responsive at 390px and 1440px.

## Run
Open `index.html` in any browser. No build step.

Built by Zulfiqar Ali · https://zulfiqarali.tech · contact.zulfi3402135@icloud.com
