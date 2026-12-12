# SHOHIN MAGAZIN

Mobile-first virtual grocery store prototype.

## Included
- Animated glass-door entrance and supermarket-style storefront
- Product catalog with categories, search, product details and prices in TJS
- Shopping cart with quantity controls and local persistence
- Installable PWA manifest, app icon and offline app-shell cache
- GitHub Pages deployment workflow

## Publish the preview once
The repository's Pages site has not been enabled yet. The workflow cannot enable Pages because the GitHub Actions token does not have repository-administration permission.

1. Open **Settings → Pages** in this repository: https://github.com/shohintajikistan/SHOHIN-MAGAZIN/settings/pages
2. Under **Build and deployment → Source**, choose **GitHub Actions**.
3. Save. The next push (or a manual workflow run) will publish the preview.

## Current prototype limitations
The checkout currently demonstrates order entry locally; it does not send orders to a store, process payments, or connect to inventory/delivery. Those require a store phone number or backend and owner-approved operational details. Product photos and sample prices are placeholders and should be replaced with the store's real catalog.

The app shell can be cached for offline reopening after the first successful visit. Product photography hosted externally still requires an internet connection unless downloaded into the app.
