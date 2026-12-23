# Smart Home Picks

Independent, cost-first guides to home, kitchen and outdoor gear. We turn wattage labels and spec sheets into monthly electricity, filter refill costs, water use and break-even months.

**Live site:** https://ksarmypori-prog.github.io/smart-home-picks/ (GitHub Pages, static HTML/CSS, no build step required).

## What is in this repo

- `index.html` — the hub: category filters (Heating & Winter, Air Quality, Kitchen, Cleaning, Outdoors & Camping) and all 14 guide cards.
- `guides/` — 14 original English guides. Each includes a cost table, an inline SVG chart, pros/cons, a "Who should skip this" section, FAQ, verdict and a spec checklist.
  - Heating & Winter: `space-heater-electricity-cost`, `heated-blanket-vs-space-heater`, `smart-thermostat-savings-math`
  - Air Quality: `dehumidifier-vs-humidifier-winter`, `air-purifier-filter-cost-5-year`
  - Kitchen: `countertop-dishwasher-water-electric`, `espresso-machine-vs-coffee-shop`, `induction-vs-gas-cooking-cost`, `water-filter-pitcher-vs-under-sink`
  - Cleaning: `robot-vacuum-maintenance-cost`
  - Outdoors & Camping: `portable-power-station-wh-math`, `rotomolded-cooler-worth-it`, `camping-stove-fuel-cost-comparison`, `sleeping-pad-r-value-guide`
- `about.html`, `contact.html`, `privacy.html`, `disclosure.html` — trust and policy pages.
- `styles.css` — shared stylesheet (system fonts, no third-party requests, responsive from 390 px).
- `sitemap.xml`, `robots.txt`, `.nojekyll` — GitHub Pages / search engine plumbing.

## Model assumptions

- Electricity: **$0.16/kWh** (flat, U.S. residential planning rate).
- Natural gas: **$1.60/therm**.
- Water + sewer: **$3.50 per 1,000 gallons**.
- All figures are estimates; every guide states its usage assumptions.

## Adding affiliate links (after program approval)

Each guide has an HTML comment `<!-- AMAZON_LINK_SLOT: ... -->` inside the `.spec-cta` block. Replace the placeholder `href="#specs"` with the approved affiliate link and add `rel="sponsored nofollow noopener" target="_blank"`. Keep the footer sentence **"As an Amazon Associate I earn from qualifying purchases."** verbatim.

Never add Amazon logos, product images or trademarks beyond that required disclosure sentence.

## Publishing

The site is plain static files — push to the repository's default branch with GitHub Pages enabled (branch root). No build step is needed.
