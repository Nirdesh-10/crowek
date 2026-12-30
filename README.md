# Crowek

A responsive website for comparing Nike shoe prices across Nike.com, Myntra, Nykaa Fashion, Ajio, Amazon.in, Flipkart and Tata CLiQ.

Search a shoe, open each store, enter the prices you see, and Crowek highlights the lowest. It does not fetch live prices.

## Add prices
Add one row per shoe per store to `prices.csv`:

`sku,name,store,price,url,checked_on`

Use digits only for the price (no ₹ or commas), the product page link for `url`, and a date such as 2026-12-30. Edit the file on the `gh-pages` branch to update the live site.

Built with plain HTML, CSS and JavaScript. Open `index.html` to run it, or publish it with GitHub Pages.

Independent project, not affiliated with or endorsed by Nike or any store listed.
