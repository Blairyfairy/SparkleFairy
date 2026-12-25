# Sparkle Fairy | Maison of Effervescence

> The lighter absinthe fairy. — A luxury botanical sparkling beverage brand concept.

![Collection campaign](assets/web/campaign.webp)

## Executive overview
Sparkle Fairy is a premium beverage venture concept and a complete static digital showroom. The proposition combines the botanical heritage of absinthe with the visual language of fine sparkling wine. Its strategic differentiation is sensory elegance, collectible packaging and a coherent flavor architecture rather than unverified wellness claims. The repository is a product-management portfolio deliverable, not an operating alcohol retailer.

## Experience and architecture
The mobile-responsive storefront provides eleven product expressions, category filtering, product detail dialogs, a persistent selection bag, indicative totals, JSON export and an adult-age acknowledgement. HTML, CSS and vanilla JavaScript require no build system or third-party runtime. Optimized WebP files support the storefront; original PNG campaign concepts remain in `assets/originals/`. `products.json` is the catalog source; regenerate `catalog.js` when changing it. No payments, customer records or analytics are transmitted.

## Publish to GitHub Pages
1. Create a repository named `SparkleFairy` on GitHub.
2. Extract this archive and upload the contents of its root folder, including `index.html`, `assets`, and `docs`, to the main branch.
3. In Settings → Pages, select Deploy from a branch, `main`, `/ (root)` and Save.
4. Open `https://YOUR-USERNAME.github.io/SparkleFairy/` after deployment.

For local testing run `python3 -m http.server 8000` from the repository root and visit `http://localhost:8000`. No secrets are required. The `.nojekyll` file preserves static paths.

## Product strategy
The signature and original botanical expressions anchor the collection; floral and orchard profiles broaden discovery, while honey and mead-inspired concepts create a distinct golden tier. Prices are illustrative hypotheses, not offers. The intended audience is adult premium-beverage buyers, luxury hospitality and gifting customers. Validate willingness to pay, sensory preferences and repeat purchase before committing to production.

## Brand and creative system
Use the same website wing emblem, wordmark, ivory background, botanical ink and muted gold across touchpoints. Preserve negative space and restrained typography. Historical AI-generated advertisements are retained as concept studies, not final packaging proofs. See [brand standards](docs/brand.md), [campaign plan](docs/campaign.md) and [launch readiness](docs/launch.md).

## Governance
Commercial launch requires verified formulation, category and origin designation, licensing, label review, trademark clearance, supplier qualification, pressure-rated packaging, distribution and compliant checkout. The existing artwork contains draft claims and Champagne wording that must be reviewed or replaced before publication as commercial advertising. GitHub Pages is suitable for a portfolio or concept showcase, not a transactional alcohol storefront; use an appropriate commercial host for production commerce.
