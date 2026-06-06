# Galaxus.ch — Test Cases

Base URL: `https://www.galaxus.ch`  
Browser: Chrome for Testing `149.0.7827.22` + ChromeDriver `149.0.7827.22`  
Last explored: 2026-05-28

---

## TC-01 — Homepage Critical Elements

**Goal:** Verify the homepage loads completely with all navigation, search, and interactive elements present and functional.

**Preconditions:**
- Fresh browser session (no cookies, no cart)
- Internet connection available

**Steps:**
1. Navigate to `https://www.galaxus.ch`
2. Wait until `document.title` equals `galaxus.ch – pretty much everything`
3. Assert `input[name="q"]` is visible and has placeholder `What are you looking for?`
4. Assert `input[name="picture"]` is present (image search)
5. Assert button with text `Sign in` is present
6. Assert button with text `Menu` is present
7. Assert cart button is present (element with `aria-label` containing "art")
8. Assert navigation contains links for: `IT + Multimedia`, `Home + Kitchen`, `Sports`, `Fashion`, `Supermarket`, `Sale`
9. Assert at least one promotional section is visible in the page body (text containing "discount" or "Ends")
10. Assert at least one editorial article link is visible (text containing "News + Trends" or "Guide" or "Product test")
11. Assert `Show more` button is visible at the bottom of the content
12. Assert total number of `<a>` tags on page is greater than 100
13. Assert total number of `<img>` tags on page is greater than 50

**Expected Results:**
- Page title is correct
- All header controls (search, sign in, cart, menu) are present
- At least 15 category links visible in nav
- At least one active promotion with an end date is shown
- Editorial content section is present
- "Show more" button exists for lazy-loaded content
- Page is rich with links and images confirming full render

---

## TC-02 — Product Search and Result Validation

**Goal:** Verify the search flow works end-to-end: typing a query, submitting, landing on the results page, and confirming relevant products are listed with prices.

**Preconditions:**
- Browser on `https://www.galaxus.ch`

**Steps:**
1. Navigate to `https://www.galaxus.ch`
2. Wait for page title to contain `galaxus`
3. Locate `input[name="q"]`
4. Click the input to focus it
5. Type the text `laptop`
6. Get the form element that wraps the search input (`input.closest('form')`)
7. Assert form action is `https://www.galaxus.ch/search`
8. Assert form method is `GET`
9. Submit the form using `form.submit()`
10. Wait until `window.location.href` contains `laptop`
11. Assert URL contains `search` or `producttype`
12. Assert `document.title` contains `Laptop` or `Notebook`
13. Assert page body text contains `products` (e.g. `7587 products`)
14. Assert at least 5 links with `/product/` in the href are present
15. Assert at least one product link href contains `notebook` or `laptop`
16. Assert filter keywords are present in body text (at least two of: `Apple`, `Lenovo`, `Windows`, `Memory`, `Brand`, `Price`)
17. Assert sort label `Sort by:` is visible on page
18. Assert `Relevance` option is visible near sort label

**Expected Results:**
- URL changes to search results page
- Title reflects the searched product type
- Product count shown (thousands of results for "laptop")
- Multiple product links with `/product/` URLs present
- Filter sidebar shows brand, price, memory, display size options
- Sort control shows Relevance as default

---

## TC-03 — Full Add-to-Cart Flow

**Goal:** Verify a product can be found via search, opened, added to cart with the correct variant selected, confirmed via modal, and correctly appears in the cart page with the right price and item details.

**Preconditions:**
- Browser on `https://www.galaxus.ch`
- Cart is empty

**Steps:**
1. Navigate to `https://www.galaxus.ch`
2. Wait for page to load
3. Click `input[name="q"]` and type `wireless mouse`
4. Submit the search form via `form.submit()`
5. Wait until URL contains `mouse` or `search`
6. Assert at least 3 product links (`/product/`) are visible
7. Read and store the product name from the first product link text or title (e.g. `Logitech MX Anywhere 3S`) — this is the **reference name**
8. Click the first product link
9. Wait until URL contains `/product/`
10. Assert `document.title` contains a product name (not just "Galaxus")
11. Store the exact product name shown in the `<h1>` of the product page as **confirmed name**
12. Assert **confirmed name** matches or contains the **reference name** from step 7
10. Assert a price element containing `CHF` is visible
11. Assert button with text `Add to cart` is present and enabled
12. Assert stock/delivery text is present (e.g. "in stock" or "Delivered")
13. Scroll to the `Add to cart` button
14. Click the `Add to cart` button
15. Wait up to 5 seconds for a modal or dialog to appear
16. Assert modal body text contains `Added to the shopping cart`
17. Assert the cart badge/counter now shows `1`
18. Click the `Go to cart` button inside the modal
19. Wait until URL equals `https://www.galaxus.ch/en/cart`
20. Assert page title contains `Cart`
21. Assert cart body contains `CHF` (total price)
22. Assert `Free of charge` or `Free` is shown next to Shipping
23. Assert `Go to checkout` button is visible
24. Assert `Remove` button is present for the cart item
25. Assert `Save for later` button is present for the cart item
26. Read the product name displayed in the cart item row
27. Assert the cart item name matches the **confirmed name** stored in step 11 (exact or partial match)
28. Assert only 1 item is listed in the cart (no duplicate or wrong article)
29. Navigate back to `https://www.galaxus.ch`
30. Assert cart badge still shows `1` (cart persists across navigation)

**Expected Results:**
- Search returns relevant mouse products
- Product page h1 name matches the link that was clicked
- Clicking Add to cart triggers a confirmation modal
- Modal confirms item was added with "Added to the shopping cart"
- Cart badge updates to 1 immediately
- Cart page lists **the exact same article** that was added — name matches product page h1
- Only 1 item in cart — no wrong or duplicate articles
- Cart shows free shipping and correct CHF total
- Cart badge persists when returning to homepage

---

## TC-04 — Product Variant Selection Changes Price

**Goal:** Verify that selecting different product variants (colour, storage, RAM) on a product page correctly updates the displayed price, confirming the variant picker is functional.

**Preconditions:**
- Browser navigated to a product with multiple variants (use MacBook Air or similar)

**Steps:**
1. Navigate directly to `https://www.galaxus.ch/en/s1/product/apple-macbook-air-2025-1360-512-gb-16-gb-ch-m4-notebooks-55650000`
2. Wait until `document.title` contains `MacBook Air`
3. Record the initial price shown (e.g. `CHF 800.–`)
4. Assert at least 2 colour variant buttons are visible in the page
5. Assert at least 2 RAM variant options are visible (16 GB, 24 GB)
6. Assert at least 2 storage options are visible (256 GB, 512 GB, 1000 GB)
7. Assert at least 2 display size options are visible (13.60", 15.30")
8. Click the `24 GB` RAM variant
9. Wait for page/price to update
10. Assert the displayed price has changed from the initial price (24 GB should be higher)
11. Assert URL has updated to reflect the new variant
12. Click the `Sky blue` colour variant
13. Wait for price update
14. Assert price is now different from the 24 GB Midnight price
15. Assert `Add to cart` button is still present and enabled after variant changes
16. Assert stock/delivery text is still shown after variant changes
17. Assert product title still contains `MacBook Air`

**Expected Results:**
- Initial price is CHF 800 (16 GB, Midnight, 512 GB)
- Switching to 24 GB RAM increases the price to CHF 900
- Switching colour changes price (Sky blue is cheaper: CHF 765 vs 800)
- URL updates with each variant selection
- Add to cart button remains enabled throughout
- Product identity (title) does not change when selecting variants

---

## TC-05 — Category Navigation and Filter Application

**Goal:** Verify that navigating to a top-level category loads a product listing, that subcategory links are present, and that applying a filter narrows down the results correctly.

**Preconditions:**
- Browser on `https://www.galaxus.ch`
- No prior filters or searches active

**Steps:**
1. Navigate to `https://www.galaxus.ch`
2. Wait until page title contains `galaxus`
3. Locate the `IT + Multimedia` link in the navigation
4. Assert its href contains `/en/s1/sector/it-multimedia-1`
5. Click the `IT + Multimedia` navigation link
6. Wait until URL contains `it-multimedia`
7. Assert page title contains `IT` or `Multimedia`
8. Assert at least 6 subcategory links are visible on the page (e.g. Notebooks, Smartphones, Tablets, TVs, Gaming, Printers)
9. Assert at least 10 product links (`/product/`) are visible
10. Assert each visible product has a price containing `CHF`
11. Assert a filter or facet area is present on the page (text containing `Filter` or `Sort`)
12. Click on the `Notebooks` subcategory link
13. Wait until URL contains `notebook`
14. Assert URL contains `/s1/` confirming we stayed in IT + Multimedia sector
15. Assert page heading or title contains `Notebook`
16. Assert at least 10 product links (`/product/`) are visible
17. Assert the product count label is visible (e.g. `7587 products`)
18. Locate a filter option for `Apple` brand and click it
19. Wait for page to reload or update with filtered results
20. Assert URL now contains `Apple` or a brand filter parameter
21. Assert all visible product names or links contain `Apple` or `MacBook` or `iPad`
22. Assert the product count has decreased compared to the unfiltered count in step 17
23. Assert an active filter indicator is visible (e.g. a tag showing `Apple` with a remove option)
24. Click the remove/clear button on the `Apple` filter tag
25. Wait for results to reload
26. Assert product count returns to the value from step 17
27. Assert the `Apple` filter tag is no longer visible

**Expected Results:**
- IT + Multimedia category page loads with subcategory tiles and product listings
- Clicking Notebooks stays within the same sector and shows a large product count
- Applying the Apple brand filter reduces the result count and shows only Apple products
- An active filter tag appears confirming the filter is applied
- Removing the filter restores the full result count
- Navigation never requires a login or account

---

## Notes

| Topic | Detail |
|-------|--------|
| Search submit | Use `form.submit()` — Enter keypress alone does not trigger navigation |
| Cart persistence | Cart badge persists across page navigations within the session |
| Variant picker | Each variant selection may trigger a URL change + price update |
| HTTP/2 errors | Add `time.sleep(1)` between consecutive navigations if `ERR_HTTP2_PROTOCOL_ERROR` occurs |
| Anti-bot | Chrome must start with `--disable-blink-features=AutomationControlled` + `navigator.webdriver` patched to `undefined` |
| No cookie banner | No GDPR overlay — tests can interact with page immediately after load |
| Modal selector | After "Add to cart": look for element containing `Added to the shopping cart` |
| Cart URL | `/en/cart` (not `/en/checkout/cart`) |
