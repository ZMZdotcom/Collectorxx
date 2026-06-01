# CollectrX — Landing Page

A pilot landing page for **CollectrX** (placeholder name): the AI-powered operating system for collectibles.

## Vision
Build the world's largest AI-powered operating system for collectibles — the trusted source of truth for collectible **ownership, valuation, and trading**. The "Bloomberg Terminal of collectibles."

## What the page covers
- **AI Scanner** — photo → identification, edition, condition, authenticity, fair value + confidence
- **Collection Tracker** — portfolio manager for collectors (value over time, wishlists, alerts)
- **AI Valuation Engine** — live fair / quick-sale / premium values, liquidity & days-to-sell
- **Marketplace** — bid / ask / last sale order book with price history (StockX / FUT inspired)
- **Why we win** — moat: identification, collection, valuation data + user trust
- **Revenue model** — Free, Premium subscription, marketplace fees, authentication, insurance/financial
- **Long-term vision** + waitlist capture

## Running it
It's a single static file — no build step. Just open `index.html` in a browser, or serve it:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Notes
- All figures (values, confidence scores, charts) are illustrative placeholders for the pilot.
- The waitlist form stores emails in `localStorage` only — wire it to a real backend before launch.
