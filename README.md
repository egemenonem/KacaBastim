# KaçaBastım

**What did your 3D print cost?** A free, no-login 3D print cost calculator that runs in your browser. Enter filament, print time, electricity, machine wear and your profit margin, and get a suggested selling price with a full cost breakdown. All from a single HTML file.

🇹🇷 [Türkçe README](README.tr.md) · 🌐 **Live demo:** https://egemenonem.github.io/kacabastim/

<!-- Add a screenshot or GIF here: ![KaçaBastım](docs/screenshot.png) -->

## Why KaçaBastım?

Pricing a print by feel usually means losing money. KaçaBastım adds up everything that actually goes into a print:

- **Full cost** – filament, electricity, machine depreciation and a failed-print allowance, plus your profit margin.
- **Clear breakdown** – donut chart and bars show where the money goes.
- **Quantity pricing** – unit price and total for any number of pieces.
- **Copy result** – one tap copies a ready-to-send price summary.
- **No account, no install** – one `index.html`; your inputs are saved in the browser.
- **Bilingual and multi-currency** – Turkish and English (🌐 button), prices in TL, $, € or £.

## How it is calculated

```
filament     = grams / 1000 × price per kg
electricity  = watts / 1000 × hours × price per kWh
depreciation = hours × machine cost per hour
subtotal     = filament + electricity + depreciation
failure      = subtotal × failure allowance %
production   = subtotal + failure
profit       = production × profit margin %
unit price   = production + profit
total        = unit price × quantity
```

Percentages in the breakdown are shares of the unit selling price.

## How to use

1. Pick a currency and enter the filament weight and price per kg (your slicer shows the weight).
2. Enter the print time, printer power in watts and your electricity price.
3. Set the failed-print allowance, machine depreciation per hour, profit margin and quantity.
4. Read the suggested selling price. Press **Copy result** to share it.

> **Tip:** The defaults are example values. Change them to your own printer and prices; they are remembered next time.

> Language and defaults: on a first visit with nothing entered, switching language also switches the example values to a matching scale (TL for Turkish, $ for English). Once you type your own numbers, switching language never changes them.

## Run locally

Just open `index.html` in a modern browser. It has no external dependencies and works offline.

## Deploy with GitHub Pages

1. Create a repository named `kacabastim` and upload `index.html`, `README.md`, `README.tr.md`, `LICENSE` and the `docs` folder.
2. **Settings → Pages → Build and deployment → Source: Deploy from a branch → `main` / `/ (root)`**.
3. After a minute your app is live at `https://<your-username>.github.io/kacabastim/`.

## Known limitations

- Prices are only formatted in the chosen currency; nothing is converted between currencies.
- Setup time, labor, taxes and shipping are not included. Add them to depreciation or profit if you need them.

## Related

Also by the same author: [Kalıp3D](https://github.com/egemenonem/kalip3d), precise no-login 3D modeling in the browser. The two apps share the language setting.

## Contributing

Issues and pull requests are welcome.

## License

[MIT](LICENSE)
