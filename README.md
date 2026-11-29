# TUSSE — The Next Compute Frontier

Static multipage frontend for GitHub Pages. Open `index.html` or run `python -m http.server 8000` in this directory for local testing. Upload the contents of this directory to your repository root, then enable Pages from the main branch/root. CNAME is prefilled with tusse.tech; configure DNS in your domain provider separately.

## Current functionality
- Responsive marketplace, 12 reference GPU models, search/filter/sort, animated SVG fan, cost estimation, configuration persistence in localStorage.
- EVM injected wallet account connection only; no signatures or transfers.
- AI and agent request builders, local instance configuration records, empty receipt registry, documentation and settings.
- Hardware artwork is illustrative, prices are illustrative, no production inventory, compute, inference, billing, onchain settlement or token integration. Do not represent these as active services.

## Engineering handoff
Implement authenticated backend, provider inventory/quotes, workload isolation, allocation, usage metering, job lifecycle, and secure settlement. Replace illustrative prices with verified quotes. Use server-side credentials and verified chain configuration. Implement receipt retrieval and provider integrations. Never publish secrets in frontend code.

Assets: original supplied TUSSE logo (cropped and transparent); approved background converted to WebP; custom SVG fan and representative GPU illustrations. Google Fonts are optional; system fallback is included.
